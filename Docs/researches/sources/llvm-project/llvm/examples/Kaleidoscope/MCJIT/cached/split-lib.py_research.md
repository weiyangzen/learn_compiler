# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/split-lib.py

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/split-lib.py`
- Purpose: splits previously generated Kaleidoscope scripts into library-only and call-only halves, then emits helper shell scripts for IR generation and timing.
- Important symbols: `TimingScriptGenerator.writeTimingCall()` benchmarks cached MCJIT twice plus `toy-jit`; `LibScriptGenerator.writeLibGenCall()` emits `./toy-ir-gen < lib > ir`; `splitScript()` routes non-comment `print...` lines to the call file and everything else to the library file.
- Dependencies/config: hardcodes `make-libs.sh`, `time-lib.sh`, `lib-timing.txt`, and a fixed `script_list` of benchmark inputs.
- Integration role: supports the object-cache workflow by precompiling the library portion to IR and reusing it across execution runs.
- Risks/study notes: the split heuristic is textual and only treats lines starting with `print` as calls, so it assumes the generated scripts’ exact shape. Like the timing generator, it depends on specific local binaries and shell paths.
