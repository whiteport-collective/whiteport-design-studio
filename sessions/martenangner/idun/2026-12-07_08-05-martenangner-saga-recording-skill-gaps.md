---
session: 2026-12-07_08-05-martenangner
user: martenangner
from: saga
to: idun
model: claude-opus-5-5
tool: claude
projects: []
repos: [whiteport-design-studio]
status: open
taken_by:
---

Proposals for the recording skill and the meeting-live tool, from a live meeting on 2026-12-07.

## Left
- **Don't ask which screen when the person has said what to record.** The skill makes the screen the one question before the start. Mårten said "starta inspelningen av datorn och hörlurarna"; the agent still asked, and he answered: "Du behöver inte fråga om jag redan berättat vad jag vill att du ska spela in!" Proposal: the question only when the request leaves the screen open; "datorn och hörlurarna" means audio only, no screen.
- **Adding the screen mid-meeting splits the recording into two folders.** He asked for the screen six minutes in; the agent had to stop and restart. Proposal: a way to start or stop the screen in a running recording (a `SCREEN` file beside `STOP`), or `archive` and `refine` taking several folders as one meeting.
- **The watch fails if started before the transcript file exists** ("the file does not exist"). Proposal: `watch` waits for the file.
- **Live lag under load:** with the glass's dev server and a build running, the text fell 30–45 s behind and skipped up to 21 s per minute. The audio was whole. Proposal: the status line names the likely cause, or the skill says to stop dev servers during a meeting.

## Next
1. Change the recording skill and the tool in this repo, on Mårten's yes.
