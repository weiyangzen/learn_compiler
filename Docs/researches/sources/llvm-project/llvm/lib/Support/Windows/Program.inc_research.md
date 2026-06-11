# Research: sources/llvm-project/llvm/lib/Support/Windows/Program.inc

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/Windows/Program.inc`
- Purpose: Windows process-launch/program-lookup implementation.
- Important symbols/config: `findProgramByName`, `Execute`, `flattenWindowsCommandLine`, `Wait`, stdio mode switching, `writeFileWithEncoding`, and `commandLineFitsWithinSystemLimits`; `Execute` handles redirects, environment blocks, affinity, detaching, and optional job-object memory limits.
- Dependencies/integration/risks/study notes: depends on `CreateProcessW`, path/UTF helpers, filesystem checks, and Win32 job/process APIs; quoting and PATH/PATHEXT handling are critical integration points, and return-code normalization plus the 32k command-line heuristic are worth checking when debugging Windows-only launch issues.
