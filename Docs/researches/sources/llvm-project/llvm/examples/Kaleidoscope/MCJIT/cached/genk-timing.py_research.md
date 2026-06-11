# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/genk-timing.py

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/genk-timing.py`
- Purpose: generates randomized Kaleidoscope benchmark programs and a shell script that times `toy-mcjit` against `toy-jit`.
- Important symbols: `TimingScriptGenerator.writeTimingCall()` emits `/usr/bin/time` invocations and redirects stdout/stderr per dataset; `KScriptGenerator` emits helper functions, random arithmetic/call-heavy functions, and explicit `printresult(...)` calls; `generateKScript()` drives one dataset.
- Dependencies/config: pure Python script using `random`; hardcodes binaries `./toy-mcjit` and `./toy-jit`, output script `time-toy.sh`, and results file `timing-data.txt`.
- Integration role: creates workload inputs for the MCJIT caching examples. It also tracks call graph reachability (`calledFunctionTable`) and total dynamic call counts for annotation in timing output.
- Risks/study notes: generated call graphs stay acyclic because random calls only target earlier function numbers; that keeps recursive accounting in `updateTotalCallCount()` safe. The timing format string has a typo (`tsytem time`). Files are opened directly with no context managers, which is acceptable for short scripts but not robust tooling.
