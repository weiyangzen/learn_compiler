# Research: sources/llvm-project/clang/utils/analyzer/SATestBenchmark.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/analyzer/SATestBenchmark.py`
Purpose: benchmarking support for analyzer qualification runs, measuring time and peak memory across repeated project builds and plotting comparisons.

Important symbols/configuration:
- `Benchmark.run()` executes `_benchmark_project()` for each project and stores concatenated CSV output.
- `_benchmark_project()` uses `ProjectTester.build()` repeatedly and records `time`, `memory`, `iteration`, `project`.
- `compare()` loads two CSVs, intersects project sets, normalizes by old-project means, and plots side-by-side seaborn boxplots.
- `_normalize_key()` creates columns like `normalized time`.

Dependencies/integration:
- Uses `SATestBuild.ProjectTester`, `SATestUtils`, `ProjectMap.ProjectInfo`, plus external `pandas`, `matplotlib`, `seaborn`.
- Reached from `SATest.py benchmark`.

Risks:
- `_benchmark_project()` returns `None` for disabled projects despite declared `DataFrame` return type; `pd.concat(results, ...)` will fail if disabled projects are present.
- Normalization uses means from the old run only; that is intentional for relative comparison, but worth noticing.
- Heavy external Python deps are mandatory for plotting.

Study notes:
- This layer measures whole-project analyzer runs, not individual diagnostics.
- The plotted metrics are relative-to-old, so values around `1.0` mean unchanged.
