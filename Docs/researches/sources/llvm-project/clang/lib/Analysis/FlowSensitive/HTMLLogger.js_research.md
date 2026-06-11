# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.js

Source group: `group-004846-d120b45cec9a`
Grouped report: `Docs/researches/groups/group-004846-d120b45cec9a_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.js`
- Purpose: client-side template engine and selection manager for the HTML logger.
- Important symbols: global `selection`, `updateSelection`, `updateSection`, `inflate`, `reinflate`, `mouseEventHandler`, `watchSelection`, `applyClassIf`, `classSelector`, `addBBColors`.
- Dependencies: operates on the DOM emitted by `HTMLLogger.html`; expects `HTMLLoggerData` JSON from `HTMLLogger.cpp`.
- Integration role: drives all interactivity: click/hover selection, conditional section visibility, template expansion with `data-for`/`data-if`/`data-let`/`data-use`, and per-basic-block coloring.
- Risks/study notes: template expressions are executed via `eval('with (data) {...}')`, explicitly trusting static templates but still making this unsuitable for untrusted content. `lastIter` uses ``${data.cfg[bb].iters}``, which stringifies the full array rather than the last iteration number; that looks like a logic bug for iteration selection defaults.
