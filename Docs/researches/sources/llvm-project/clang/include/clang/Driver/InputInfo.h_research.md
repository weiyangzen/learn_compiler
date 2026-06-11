# Research: sources/llvm-project/clang/include/clang/Driver/InputInfo.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/InputInfo.h`
- Purpose: small wrapper describing an input/output artifact passed between driver jobs.
- Important symbols: `InputInfo` class distinguishes `Nothing`, `Filename`, `InputArg`, and internal `Pipe`; stores associated `Action*`, `types::ID`, and base input string; provides accessors and `getAsString()`.
- Dependencies/integration: used heavily in `Command`, `Tool`, and driver job construction to describe files and synthetic inputs.
- Risks: tagged union relies on correct `Kind` checks; `Pipe` exists in the enum but has no public constructor in this header view.
- Study notes: conceptually simple but everywhere in the driver data flow.
