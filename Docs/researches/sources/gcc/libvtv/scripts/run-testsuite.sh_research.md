# Research: sources/gcc/libvtv/scripts/run-testsuite.sh

## Purpose
This Bash script is an ad hoc test runner for the non-DejaGNU `other-tests` area. It composes compiler flags from libstdc++ helpers, compiles many VTV test programs under different verification modes, executes the resulting binaries, and reports `PASS`/`FAIL` lines.

## Important APIs/Data Structures
- The main shell interfaces are `testsuite_flags --build-includes`, `testsuite_flags --build-cxx`, `get_lib_path`, repeated `CMD=...` build recipes, and direct `./a.out` execution.
- Important data sets are `TESTS`, `TESTS_COMPOUND_parts`, `TESTS_COMPOUND_events`, `DLOPEN_TESTS`, `MEMPOOL_TESTS`, `PASS_FAIL_TESTS`, `LOPT_LEVELS`, and `LDATA_MODELS`.

## Control Flow
The script resolves compiler and include flags first, then iterates over data models and optimization levels to compile and run the regular unit tests with `-fvtable-verify=std`.
It then builds multi-file cases, emits a bank of shared objects for the `dlopen` tests, reruns the core tests under `-fvtable-verify=preinit`, precompiles `vtv_malloc.cc`/`vtv_utils.cc` for mempool tests, and finally assembles and links the `environment-fail-*` cases.

## Dependencies
It depends on Bash, `as`, `grep`, `rm`, a sibling libstdc++ build that provides `testsuite_flags`, the VTV runtime build output in `.libs`, and POSIX libraries such as `dl` and `pthread`.

## Integration Points
The script is invoked by `testsuite/other-tests/Makefile.am` as the `check-script` target, so it is the execution path for the hand-written regression cases that sit outside DejaGNU.

## Risks
- Several path/name assumptions look stale: `LGCC_SRC=$SRC_DIR/testsuite` does not mirror the actual `libvtv.cc`, `libvtv.mempool.cc`, and `other-tests` subdirectories listed in this checkout.
- `TESTS_COMPOUND_events` references `event-definitions.cc`, but the actual source file is `event-defintions.cpp`; that typo makes the compound event case fragile.
- `MEMPOOL_TESTS` names `.c` files even though the sources are `.cc` here.
- The parts-test loop prints `PASS $T $OL` without defining `T` in that scope, so result labeling is inconsistent even when the commands succeed.
- The script defines `TESTS_COMPOUND_events` but never executes it.

## Test/Build Signals
The intended signal is a stream of `PASS` lines for every compiled case. In practice, this script itself is a useful build-health indicator because path drift or filename drift will fail before the runtime is even tested.
