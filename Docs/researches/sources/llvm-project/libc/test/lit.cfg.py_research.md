# Research: sources/llvm-project/libc/test/lit.cfg.py

## Purpose
Canary Lit configuration that prevents direct invocation of this source-tree config.

## Important APIs/data structures
Uses `lit_config.fatal` with a message explaining that tests should be run through `<build>/bin/llvm-lit`.

## Control flow
When loaded directly by Lit, the file immediately emits a fatal diagnostic.

## Dependencies
Depends on Lit providing `lit_config`; real test configuration is expected to come from generated site config in the build tree.

## Integration points
Protects the test suite from being run with missing build-directory substitutions and configuration.

## Risks
Users invoking `lit` directly from the source tree will see a fatal error by design.

## Test/build signals
The expected signal is a clear fatal message for direct invocation; successful normal test runs should bypass this file through llvm-lit site config.
