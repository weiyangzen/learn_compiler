# Research: sources/llvm-project/clang/test/Analysis/LifetimeSafety/benchmark.py

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/LifetimeSafety/benchmark.py`
Benchmark harness for lifetime-safety analysis scaling. It synthesizes C++ workloads (`cycle`, `merge`, `nested_loops`, `switch_fan_out`), compiles them with `-ftime-trace` and `-Wlifetime-safety`, extracts phase timings (`LifetimeSafetyAnalysis`, `FactGenerator`, `LoanPropagation`, `LiveOrigins`), fits a power-law complexity via `scipy`, and emits a Markdown report. Risks: external dependencies (`numpy`, `scipy`), fixed 60s timeout, and conclusions depend on trace event names remaining stable.
