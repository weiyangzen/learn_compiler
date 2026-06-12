# Research: sources/llvm-project/lldb/cmake/modules/debugserverConfig.cmake

## Purpose
Provides debugserver standalone CMake option defaults that mirror relevant LLDB configuration.

## Important APIs/Data Structures
- Defines `LLDB_USE_ENTITLEMENTS` as a CMake option controlling whether code signing uses entitlements when available.

## Control Flow
When included by debugserver standalone configuration, it sets the option default before debugserver build logic consumes it.

## Dependencies
Depends only on CMake option handling and downstream debugserver code that reads `LLDB_USE_ENTITLEMENTS`.

## Integration Points
Keeps debugserver standalone builds aligned with the LLDB-wide entitlement option from `LLDBConfig.cmake`.

## Risks
The file intentionally duplicates only a subset of LLDB options, so standalone debugserver can diverge from full LLDB configuration if more shared options become necessary.

## Test/Build Signals
Configure output/cache should show `LLDB_USE_ENTITLEMENTS`; code-signing steps in debugserver builds validate the option's effect.
