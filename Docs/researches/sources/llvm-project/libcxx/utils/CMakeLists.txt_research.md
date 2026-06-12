# Research: sources/llvm-project/libcxx/utils/CMakeLists.txt

## Purpose
Defines libc++ utility CMake targets for regenerating generated headers, module inputs, Unicode tables, and tests.

## Important APIs/Data Structures
Targets libcxx-generate-feature-test-macros, libcxx-generate-std-cppm-in-file, libcxx-generate-std-compat-cppm-in-file, libcxx-generate-extended-grapheme-cluster-tables/tests, libcxx-generate-escaped-output-table, libcxx-generate-width-estimation-table, libcxx-indic-conjunct-break-table, and aggregate libcxx-generate-files.

## Control Flow
Each custom target invokes a Python generator with fixed output paths. The aggregate target depends on all generator targets.

## Dependencies
Depends on Python3_EXECUTABLE, LIBCXX_SOURCE_DIR, and generator scripts not analyzed here.

## Integration Points
Integrated with CI via run-buildbot check-generated-output, which runs libcxx-generate-files and rejects uncommitted generated changes.

## Risks
Incorrect output paths or missing dependencies cause stale generated files. Since commands write into source/test trees, generator changes must be reviewed carefully.

## Test/Build Signals
Build signal is successful execution of custom targets and clean git diff after generation.
