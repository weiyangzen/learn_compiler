# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/genk-timing.py

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/genk-timing.py`
- Purpose: same benchmark-input generator pattern as the cached script, but targets the “complete” toy binary that switches between JIT and MCJIT through flags.
- Important symbols: `TimingScriptGenerator.writeTimingCall()` emits three runs per dataset: original MCJIT, lazy MCJIT, and classic JIT; `KScriptGenerator` is the same randomized Kaleidoscope workload generator with call-graph accounting.
- Dependencies/config: hardcodes `./toy` with options `-suppress-prompts`, `-use-mcjit=true|false`, and `-enable-lazy-compilation=true|false`; writes `time-toy.sh` and `timing-data.txt`.
- Integration role: provides comparable workloads for evaluating lazy compilation effects in the more feature-complete executable.
- Risks/study notes: the script structure intentionally mirrors the cached version, so differences mainly reflect command-line API changes in the target binary. As above, `updateTotalCallCount()` assumes an acyclic call graph, which the generator maintains by only calling earlier functions.
