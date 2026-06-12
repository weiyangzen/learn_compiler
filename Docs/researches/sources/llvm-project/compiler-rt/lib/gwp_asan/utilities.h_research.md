# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/utilities.h

## Purpose
This header provides small fatal-check helpers for GWP-ASan. It centralizes condition checking and delegates platform-specific termination and error-code formatting to non-inline `die` functions.

## Important APIs/Data Structures
The public API is `gwp_asan::die`, `gwp_asan::dieWithErrorCode`, `gwp_asan::check`, and `gwp_asan::checkWithErrorCode`. The inline functions use `GWP_ASAN_ALWAYS_INLINE` and `GWP_ASAN_LIKELY` from `gwp_asan/definitions.h`.

## Control Flow
`check` returns immediately when `Condition` is likely true, otherwise calls `die(Message)`. `checkWithErrorCode` follows the same branch structure and calls `dieWithErrorCode(Message, ErrorCode)` on failure.

## Dependencies
The file depends on GWP-ASan macro definitions and standard integer/size types from `<stdint.h>` and `<stddef.h>`. It intentionally avoids allocator or runtime state dependencies.

## Integration Points
These helpers are used by GWP-ASan code and tests as lightweight assertions. Their non-inline termination functions provide a platform customization point while the inline wrappers keep call sites cheap.

## Risks
Because the wrappers are always-inline, changes affect many call sites at compile time. The death behavior is controlled elsewhere, so header users rely on link-time availability of `die` and `dieWithErrorCode`.

## Test/Build Signals
`tests/utilities.cpp` directly validates message formatting and non-crashing true branches. Compile success across GWP-ASan users confirms the header remains self-contained enough for utility call sites.
