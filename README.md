# agent-harness

> **Archiviato il 31/10/2026.** Skill, comandi, workflow e strumenti ora stanno in [zorahrel/jarvis](https://github.com/zorahrel/jarvis). Questo repo resta leggibile ma non si aggiorna più.

Skill, regole e strumenti per gli agenti AI che lavorano da soli per ore:
[Claude Code](https://claude.com/claude-code), Codex, OpenClaw, Muse, jcode.
Si chiamava `claude-harness`, ma quasi tutto qui funziona con qualunque agente:
ora lo dice anche il nome.

*(English version below — [jump](#english).)*

## In due parole, se non sei uno sviluppatore

Un agente di programmazione (Claude Code, Codex e simili) è un assistente che
scrive software e ha accesso al tuo computer. Hanno tutti un difetto noto: **su
compiti lunghi si perdono**. Dicono «fatto» quando non lo è, riscrivono cose che
funzionavano, o costruiscono difese contro problemi che non esistono invece di
finire quello che gli hai chiesto.

Questo repository contiene otto istruzioni scritte a mano che gli tolgono
quelle abitudini. Non è un programma da installare: sono **file di testo** che
l'agente legge da solo e che cambiano il suo comportamento. Si copia quello che
serve e si lascia il resto.

Le due che cambiano di più la giornata:

- **`grill-me`** — prima di partire, l'agente ti interroga sul piano finché non
  resta un dubbio: una domanda alla volta, con la risposta che consiglia lui in
  cima. Serve a non scoprire dopo tre ore che avevate in mente due cose diverse.
- **`gauntlet-loop`** — divide un lavoro in pezzi, e per ogni pezzo mette un
  secondo agente che *esegue davvero* il controllo invece di fidarsi. Se il
  controllo non è stato fatto, lo dice: «non verificato» non diventa mai
  «fatto».

Il filo che le tiene insieme è uno solo: **un lavoro è finito quando una prova
lo dimostra**, non quando l'agente ha finito le idee.

Una delle regole di [RULES.md](RULES.md) riguarda il modo in cui l'agente ti fa
domande. Quando gli serve che tu scelga, usa il **menu a scelte** del suo
harness (`AskUserQuestion` in Claude Code, `request_user_input` in Codex e Muse
quando lo offrono): una domanda per scelta, la consigliata per prima, il testo
libero sempre disponibile. Viene da una misura
su un mese di messaggi scritti agli agenti, dove l'idea opposta, un menu che
indovina cosa stai per scrivere, ci prendeva al massimo nel 6% circa dei casi,
quasi solo sui «vai» e sugli «ok». Storia e numeri in
[docs/menus-that-ask.md](docs/menus-that-ask.md) (in inglese).

## Cosa c'è dentro

| Cartella | A cosa serve |
|---|---|
| `skills/grill-me` | Ti interroga sul piano finché non resta un bivio aperto. Una domanda per volta, la risposta consigliata per prima. |
| `skills/gauntlet-loop` | Quando usare il ciclo con i critici, quando no, e come si scrive un traguardo che può fallire davvero. |
| `skills/senior-pass` | Una passata da ingegnere senior su un progetto che esiste già: misura, mappa l'architettura, poi spazza undici assi — e **applica** le correzioni invece di elencartele. |
| `skills/config-security-audit` | Controlla la configurazione di un agente (`.claude/`, server MCP, hook, impostazioni) cercando chiavi esposte, superfici di attacco e permessi troppo larghi. Esce con errore se trova qualcosa di grave: si può mettere in CI. |
| `skills/graphify` | Costruisce un grafo della conoscenza da una cartella di file (codice, documenti, paper, immagini, video) e poi risponde alle domande interrogandolo. |
| `skills/tool-forge` | Quando l'agente rifà a mano la stessa cosa su un sito o un'API per la terza volta, lo dice in una riga e scrive da solo la bozza di un tool, provata sul caso vero. Attivarlo resta una scelta tua. |
| `skills/domain-model`, `skills/ubiquitous-language` | Domain-driven design: mappe di contesto, ADR, e tenere onesto il vocabolario del progetto. |
| `skills/zoom-out` | Alza lo sguardo dal diff alla forma del problema. Utile quando non conosci quella zona di codice. |
| `workflows/gauntlet.js` | Il motore del ciclo: un lavoratore per pezzo, un critico che esegue il controllo, si ripete finché il traguardo è verde — o si spiega perché non lo è. |
| `commands/` | `/vai` (procedi da solo e riporta onestamente), `/spec` (sviluppo guidato dalle specifiche: proponi, approva, costruisci, verifica), `/commit`, `/recap`, `/caveman`. In italiano. |
| `tools/moondream` | Un comando per far *guardare* un'immagine all'agente senza bruciargli il contesto: didascalie, domande libere, riquadri e punti su un oggetto. Usa la cloud gratuita di Moondream (5.000 richieste al giorno) e ripiega su un modello locale solo se serve. |
| `tools/cablecheck.sh` | Ti dice cosa sa fare davvero un cavo USB-C che hai in mano: solo ricarica, oppure anche dati e video. Ventiquattro righe, nessuna dipendenza. |
| `tools/ui-audit.js` | Misura la geometria vera di una pagina invece di chiedere a un modello se «sembra a posto»: elementi disallineati di pochi pixel, spaziature irregolari, sovrapposizioni, bottoni troppo piccoli da toccare. Si incolla nella console del browser e restituisce numeri, non opinioni. |
| `tools/pc`, `tools/pc-wake` | Accendono, spengono e interrogano un secondo computer dal Mac (Wake-on-LAN + ssh), per scaricargli i lavori pesanti — un modello locale gira lì invece che sulla macchina su cui stai lavorando. I dati della tua rete stanno in un file di configurazione, non nello script. |
| `tools/mac-link` | Dà a una sessione cloud (Claude Code sul web, un container effimero) una shell sul tuo Mac: la porta nel tuo tailnet Tailscale e ci entra col Login remoto di macOS. Chiavi e nomi arrivano dai secret dell'ambiente, non dallo script. |
| `docs/menus-that-ask.md` | Un mese di misure: perché i menu che indovinano cosa scriverai non servono, e quelli che ti chiedono una scelta sì. In inglese. |

## Con quale agente funziona

| Pezzo | Dove funziona |
|---|---|
| `RULES.md`, `docs/` | Ovunque: le regole si incollano nelle istruzioni dell'agente (`CLAUDE.md`, `AGENTS.md`). |
| `skills/` | Ogni agente che legge le skill in formato `SKILL.md`: Claude Code, Codex, OpenClaw, Muse, jcode. |
| `tools/` | Ovunque: sono comandi da terminale. |
| `workflows/gauntlet.js` | Solo Claude Code: lo esegue il suo tool Workflow. |
| `commands/` | Slash command di Claude Code. Sono file di testo: per un altro agente si copiano come `SKILL.md`. |

## Progetti vicini

- **[mcp-hot-gateway](https://github.com/zorahrel/mcp-hot-gateway)** — monta e
  smonta server MCP mentre l'agente lavora: gli strumenti compaiono subito, senza
  riavviare la sessione. È il pezzo che tiene sotto un solo tetto tutti gli MCP
  che questo harness usa, e si installa da solo.

## La parte interessante: come finisce il ciclo

Quasi tutti i cicli di questo tipo si fermano su un contatore e chiamano
«successo» il fatto di aver esaurito i tentativi. Questo distingue tre finali e
non li confonde mai:

- **verde** — ogni pezzo verificato contro il traguardo, controllo di regressione incluso
- **rosso** — misurato, e non passa
- **non verificato** — nessuno ha davvero controllato: un critico è morto, è
  stato saltato, o il budget è finito a metà

Si rifiuta anche di ripetere un pezzo il cui giro non ha cambiato niente: se
la fotografia dell'albero di lavoro (uno sha di `git write-tree` su un indice
privato) è identica a quella del giro prima, un altro giro compra la stessa
risposta a prezzo pieno.

Dal secondo giro non riparte un critico aperto su tutta la change: un solo
verifier controlla un'affermazione stretta, «i difetti D1..Dn sono chiusi nel
diff dall'ultima fotografia, il controllo è verde, il fix non ha rotto niente».
Se il fix ha rotto qualcosa che funzionava, il pezzo si ferma e va a un umano
(`escalate`), senza un giro in più. Ciò che il verifier vede fuori
dall'affermazione arriva all'umano (`outOfScope`) senza far girare altri giri.

Lavoratori e verifier girano sugli agenti `worker` e `verifier` di
`~/.claude/agents/` (meno strumenti e niente CLAUDE.md nel verifier: circa la
metà dei token al primo turno). Chi non li ha installati ricade sul subagent di
default, e il log lo dice.

```bash
node workflows/gauntlet.test.mjs
```

I test sostituiscono la chiamata al modello, quindi girano offline in circa un
secondo: 34 asserzioni, nessuna rete, nessun costo.

## Installazione

Ogni pezzo si adotta da solo, non serve prendere tutto.

```bash
git clone https://github.com/zorahrel/agent-harness.git
cd agent-harness

# una skill, nella cartella che legge il tuo agente
ln -s "$PWD/skills/grill-me" ~/.claude/skills/     # Claude Code
ln -s "$PWD/skills/grill-me" ~/.agents/skills/     # Codex e Muse
ln -s "$PWD/skills/grill-me" ~/.openclaw/skills/   # OpenClaw
ln -s "$PWD/skills/grill-me" ~/.jcode/skills/      # jcode

# il workflow (solo Claude Code, si invoca con il tool Workflow)
mkdir -p ~/.claude/workflows
ln -s "$PWD/workflows/gauntlet.js"       ~/.claude/workflows/
ln -s "$PWD/workflows/gauntlet.test.mjs" ~/.claude/workflows/

# un comando
ln -s "$PWD/commands/vai.md" ~/.claude/commands/
```

Poi chiedi al tuo agente di usare `grill-me` (in Claude Code basta `/grill-me`):
se risponde, è installata.

### I tool in `tools/`

Sono comandi da terminale, indipendenti dal resto. Si mettono dove il PATH
li vede:

```bash
ln -s "$PWD/tools/moondream"     ~/bin/
ln -s "$PWD/tools/cablecheck.sh" ~/bin/
```

`cablecheck.sh` non va configurato: collega il cavo e lancialo.

`moondream` ha bisogno di una chiave, gratuita e senza carta di credito da
[moondream.ai](https://moondream.ai) — 5.000 richieste al giorno:

```bash
mkdir -p ~/.config/moondream
echo "MOONDREAM_API_KEY=la-tua-chiave" > ~/.config/moondream/.env
moondream --selftest   # esce 0 e dice «vede: Red»
```

Oppure, se preferisci che la chiave venga **provata prima** di essere scritta:

```bash
ln -s "$PWD/tools/moondream-key" ~/bin/
moondream-key            # legge la chiave dagli appunti, la verifica, poi la installa
moondream-key --check    # controlla quella già installata
```

Esiste per un motivo preciso: una chiave scritta nel file e scoperta morta dopo
ti lascia con un servizio che *sembra* configurato e non funziona. Qui si
installa solo dopo che ha risposto.

Poi: `moondream foto.jpg` per una didascalia, `moondream foto.jpg "quante
persone ci sono?"` per una domanda, `--detect "bottone login"` per i riquadri.
Senza chiave cerca una [Moondream Station](https://moondream.ai/station) locale
su `:2020`; se non trova nessuno dei due te lo dice ed esce, invece di
inventarsi una risposta.

`mac-link` serve dentro una sessione cloud, non sul Mac. Sul Mac va acceso il
Login remoto (Impostazioni → Generali → Condivisione); nell'ambiente cloud vanno
messi come secret `TS_AUTHKEY` (auth key Tailscale *ephemeral*, con un tag),
`MAC_HOST`, `MAC_USER` e `MAC_SSH_KEY` (la chiave privata la cui pubblica sta in
`~/.ssh/authorized_keys` sul Mac). Poi, nello script di setup dell'ambiente o a
mano:

```bash
tools/mac-link up               # Tailscale + ssh, entra nel tailnet
tools/mac-link ssh 'df -h /'    # un comando sul Mac
```

Senza `TS_AUTHKEY` stampa un link di login da aprire; senza `MAC_SSH_KEY`
genera una chiave nuova e ti mostra la pubblica da autorizzare. Il tag della
chiave serve a un ACL che lasci al container solo la porta 22 del Mac: senza,
il container vede tutto il tuo tailnet.

**Se il symlink viene rifiutato:** su alcune installazioni Claude Code protegge
`~/.claude/skills/` da scritture esterne. In quel caso installa le skill tramite
una cartella marketplace fuori da `~/.claude`, oppure copiale invece di
collegarle (`cp -R` al posto di `ln -s`).

## Lingua

Le skill e il workflow sono in inglese; i comandi in `commands/` e alcune skill
sono in italiano, perché è la lingua in cui vengono usati. Funzionano uguale in
entrambe: traducili se preferisci, il comportamento non cambia.

Le cinque regole che tutto questo esiste per far rispettare stanno in
[RULES.md](RULES.md).

## Licenza

[MIT](LICENSE) — prendi quello che ti serve, anche per lavoro.

---

<a name="english"></a>

# agent-harness (English)

Skills, rules and tools for AI coding agents that survive long, autonomous runs:
[Claude Code](https://claude.com/claude-code), Codex, OpenClaw, Muse, jcode. It
used to be called `claude-harness`; almost everything here works with any agent,
and now the name says so. Plus the five [rules](RULES.md) it all exists to
enforce.

**If you are not a developer:** a coding agent (Claude Code, Codex and the like)
is an assistant that writes software and has access to your machine. On long
tasks they all drift: they say "done" when it isn't, rewrite things that worked,
or build defenses against problems that don't exist instead of finishing what
you asked. This repository is eight hand-written instruction files that take
those habits away. Nothing to install: the agent reads them by itself.

Nothing here is a framework. Each piece is a plain file the harness already knows
how to load, and each one can be adopted on its own.

**Menus that ask, not menus that guess.** One of the [rules](RULES.md) is about
how the agent asks you things: when it needs you to choose, it uses the
harness's choice tool (`AskUserQuestion` in Claude Code, `request_user_input`
in Codex and Muse when they offer it), one question per decision, recommended option first, free text always open. It came out of
measuring a month of messages to agents, where the opposite idea, a menu that
predicts what you will type, was right about 6% of the time at best, almost
only on "go" and "ok". The story and the numbers:
[docs/menus-that-ask.md](docs/menus-that-ask.md).

| Path | What it is |
|---|---|
| `skills/grill-me` | Interrogates a plan until no fork is left open — one question at a time, recommended answer first. |
| `skills/gauntlet-loop` | When to reach for the critic loop, when not to, and how to write a bar that can fail. |
| `skills/senior-pass` | A full senior-engineer pass over an existing project: measure the bar first, map the architecture, sweep eleven axes — and apply the fixes rather than filing them. In Italian. |
| `skills/config-security-audit` | Audits an agent configuration (`.claude/`, MCP servers, hooks, settings) for secrets, injection surface, over-permissive allow-lists. Exits non-zero on HIGH findings, so it works as a CI gate. |
| `skills/graphify` | Builds a persistent knowledge graph from a folder of files (code, docs, papers, images, video) and answers questions by querying it. In Italian. |
| `skills/tool-forge` | When the agent repeats the same manual work on a site or API for the third time, it says so in one line and drafts the tool itself, tested on the real case. Turning it on stays with a human. |
| `skills/domain-model`, `skills/ubiquitous-language` | Domain-driven design: context maps, ADRs, keeping the vocabulary honest. |
| `skills/zoom-out` | Steps back from the diff to the shape of the problem. |
| `workflows/gauntlet.js` | Fan out one worker per piece, pair each with a critic that *runs* the check, loop until the bar is green — or report honestly why it isn't. |
| `commands/` | `/vai` (go autonomous, report honestly), `/spec` (spec-driven development: propose, approve, build, verify), `/commit`, `/recap`, `/caveman`. In Italian. |
| `tools/moondream` | Lets the agent *look* at an image without burning its context: captions, free-form questions, bounding boxes, points. Cloud-first (Moondream's free tier, 5k requests/day), falls back to a local model only when it has to. |
| `tools/cablecheck.sh` | Tells you what a USB-C cable can actually do — charge only, or data and video too. 24 lines, no dependencies. macOS. |
| `tools/ui-audit.js` | Measures a page's real geometry instead of asking a model whether it "looks fine": near-miss alignments, irregular spacing, overlaps, tap targets under 44px. Paste it into the browser console; it returns numbers, not opinions. |
| `tools/pc`, `tools/pc-wake` | Wake, sleep and query a second machine from your Mac (Wake-on-LAN + ssh), so heavy local models run there instead of on the laptop you are working on. Your network details live in a config file, not in the script. |
| `tools/mac-link` | Gives a cloud session (Claude Code on the web, an ephemeral container) a shell on your Mac: joins your Tailscale tailnet in userspace mode and reaches macOS Remote Login through it. Keys and names come from the environment's secrets, not from the script. |
| `docs/menus-that-ask.md` | A month of measurements: why menus that guess what you will type did not pay off, and menus that ask for a decision made the cut. |

**Which agent runs what.**

| Piece | Works with |
|---|---|
| `RULES.md`, `docs/` | Any agent: paste the rules into its instructions (`CLAUDE.md`, `AGENTS.md`). |
| `skills/` | Any agent that reads `SKILL.md` skills: Claude Code, Codex, OpenClaw, Muse, jcode. |
| `tools/` | Anywhere: they are terminal commands. |
| `workflows/gauntlet.js` | Claude Code only: its Workflow tool runs it. |
| `commands/` | Claude Code slash commands. They are plain text: for another agent, copy one in as a `SKILL.md`. |

**Nearby:** [mcp-hot-gateway](https://github.com/zorahrel/mcp-hot-gateway) mounts
and unmounts MCP servers at runtime — tools appear instantly via
`list_changed`, no session restart. It is what keeps every MCP this harness uses
under one roof.

**How the gauntlet loop ends.** Most loops of this shape stop on a counter and
call it success. This one distinguishes **green** (verified against the bar,
regression included), **red** (measured, does not pass) and **unverified**
(nobody actually checked) — and never conflates them. It also refuses to re-run a
piece whose round changed nothing: an identical tree snapshot means another round
buys the same answer at full price. From round 2 it does not re-audit the whole
change: one verifier checks a narrow claim (the listed defects are closed in the
fix diff, the check is green, the fix broke nothing), and a fix that broke what
worked is escalated to a human instead of buying round N+1. Workers and
verifiers run on lean `worker` / `verifier` agent types when installed, and fall
back to the default subagent when not.

Install: clone, then link a skill where your agent looks for skills:
`~/.claude/skills/` (Claude Code), `~/.agents/skills/` (Codex, Muse),
`~/.openclaw/skills/` (OpenClaw), `~/.jcode/skills/` (jcode). If the symlink is
refused (Claude Code write-protects `~/.claude/skills/` on some setups), install
through a marketplace directory outside `~/.claude`, or copy instead of linking.
