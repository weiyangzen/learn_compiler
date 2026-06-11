# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/split-lib.py

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/split-lib.py`
- Purpose: splits generated `.k` programs into reusable library and call files for the “complete” MCJIT/JIT benchmarking workflow.
- Important symbols: `TimingScriptGenerator.writeTimingCall()` benchmarks cached lazy MCJIT twice and classic JIT once using the unified `./toy` binary; `LibScriptGenerator.writeLibGenCall()` uses `-dump-modules` to turn library input into IR.
- Dependencies/config: hardcoded options include `-suppress-prompts`, `-use-mcjit`, `-enable-lazy-compilation`, `-use-object-cache`, and `-input-IR`; output helpers are `make-libs.sh`, `time-lib.sh`, and `lib-timing.txt`.
- Integration role: prepares the two-phase benchmark where library code is compiled once to IR/object-cache-friendly form and the call driver is run repeatedly against it.
- Risks/study notes: like the cached splitter, the partition logic is purely line-prefix based and assumes generated scripts put every executable driver line under `print...`. It is workflow glue, not a general Kaleidoscope parser.
