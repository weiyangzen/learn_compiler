# Research: sources/llvm-project/clang/utils/analyzer/SATestUtils.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/analyzer/SATestUtils.py`
Purpose: shared utility helpers for analyzer regression scripts.

Important symbols/configuration:
- `which()` resolves executables from `PATH`.
- File helpers: `has_no_extension()`, `is_valid_single_input_file()`.
- Formatting helpers: `time_to_str()`, `memory_to_str()`; the latter optionally uses `humanize`.
- `check_and_measure_call()` wraps subprocess execution and, when `psutil` is installed, polls descendant RSS to estimate peak memory.
- `run_script()` chmods and executes project-local scripts, logging failures.
- `is_comment_csv_line()` recognizes `#`-commented CSV rows.

Dependencies/integration:
- Shared by `SATestBuild.py` and benchmarking code.
- External optional deps: `psutil`, `humanize`.

Risks:
- `which()` checks existence, not executability.
- Peak memory is sampled every 0.5s, so short spikes can be missed.
- `run_script()` mutates execute bits on the target script and exits the process on failure.

Study notes:
- `check_and_measure_call()` is the abstraction that makes benchmark and build timing consistent across the analyzer tooling.
