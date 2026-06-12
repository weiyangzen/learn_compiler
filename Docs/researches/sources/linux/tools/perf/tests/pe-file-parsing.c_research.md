# Research: sources/linux/tools/perf/tests/pe-file-parsing.c

## Purpose
Validates PE/COFF build-id, debuglink, and symbol loading support for the bundled `pe-file.exe` test binary and its separate debug file.

## Important APIs/Data Structures
Key routines are `run_dir()` and `test__pe_file_parsing()`. It uses `filename__read_build_id()`, `filename__read_debuglink()`, `dso__new()`, `dso__load_bfd_symbols()`, `dso__sort_by_name()`, and `dso__find_symbol_by_name()`.

## Control Flow
The test locates either `./tests` in a development tree or the installed tests directory from `get_argv_exec_path()`. It reads and compares the expected build ID from the PE file, checks the debuglink name, verifies the debug file build ID, loads BFD symbols, and confirms that `main` is present.

## Dependencies
Requires `HAVE_LIBBFD_SUPPORT`; otherwise the suite returns `TEST_SKIP`. It depends on the generated PE fixtures, libbfd-backed DSO symbol loading, build-id helpers, and filesystem access.

## Integration Points
Registered as `PE file support` in the perf C test harness. It complements the adjacent source fixture `pe-file.c` and validates installed test data layout.

## Risks
The expected build ID is hard-coded, so fixture rebuilds must preserve or update the value. Missing installed fixtures or libbfd support cause skips rather than behavioral coverage.

## Test/Build Signals
Uses `TEST_ASSERT_VAL()` for precise failures. `TEST_OK` means build IDs, debuglink, and BFD symbol lookup all matched; `TEST_SKIP` means no usable fixture directory or no libbfd support.
