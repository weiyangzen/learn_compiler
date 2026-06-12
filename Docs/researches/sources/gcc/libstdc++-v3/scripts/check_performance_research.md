# Research: sources/gcc/libstdc++-v3/scripts/check_performance

## Purpose
Builds and runs libstdc++ performance tests, including single-threaded and threaded variants selected by markers embedded in the test sources.

## Important APIs/Data Structures
- Inputs: `SRC_DIR`, `BUILD_DIR`, and `testsuite_files_performance`.
- External helper: `$BUILD_DIR/scripts/testsuite_flags`.
- Derived command pieces: runtime path link flags, `THREAD_FLAG=-pthread`, static test support library `./libtestc++.a`, and per-test `STD=` / `TEST_[SBT][0-9]*` markers extracted with `sed`.

## Control Flow
The script validates Bash, computes the compiler command, appends a UTC timestamp to `libstdc++-performance.sum`, then iterates over each listed performance test. It parses optional `STD=` directives to override the language standard and scans for `TEST_S*`, `TEST_B*`, and `TEST_T*` markers to decide whether to build single-threaded, both, or threaded variants. Executables are run immediately after successful compilation, and XML-like output captured to `tmp.<file>` is renamed to `<file>.xml` when non-empty.

## Dependencies
Depends on bash, `testsuite_flags`, the local test manifest, `libtestc++.a`, and shell utilities such as `sed`, `basename`, and `date`.

## Integration Points
Consumes the performance-specific file list produced by `create_testsuite_files`. It also emits results into `$BUILD_DIR/testsuite/libstdc++-performance.sum`, integrating with broader performance test reporting.

## Risks
Like `check_compile`, it relies on shell parsing of source annotations and assumes local manifests and support libraries exist. Inline extraction of `STD=` and `TEST_*` tokens from source text is brittle if test formatting changes. Executables run directly from the build directory, so environment or runtime-path mistakes surface here.

## Test/Build Signals
Signals include the timestamped summary file, per-test compile/run output, generated `.exe` binaries, and optional `.xml` result files. Compile failures are echoed with the full failing command line.
