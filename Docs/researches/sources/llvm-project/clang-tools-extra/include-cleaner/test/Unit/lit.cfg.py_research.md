# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/Unit/lit.cfg.py

## Purpose
Configures lit to run include-cleaner GoogleTest unit tests.

## Important APIs/data structures
Uses `lit.formats.GoogleTest`, `config.name`, `test_source_root`, `test_exec_root`, platform-specific shared-library path variables, and `CLANG_NO_DEFAULT_CONFIG`.

## Control flow
Sets the unit-test format, source/execution roots, chooses `DYLD_LIBRARY_PATH`, `PATH`, or `LD_LIBRARY_PATH` by platform, appends library directories, and disables default clang config loading.

## Dependencies
Depends on lit, platform detection, configured build variables, and built unit-test binaries.

## Integration points
Allows `check-clang-include-cleaner` to discover and run include-cleaner unit tests.

## Risks
Dynamic loader path logic is platform-sensitive. The file references `sys.platform` without an import in the visible source, relying on test environment behavior or broader config context.

## Test/build signals
Lit discovery of `ClangIncludeCleanerTests` under the GoogleTest format validates this config.
