# Research: sources/linux/arch/arm64/include/asm/cpucaps.h

## Purpose
Adds compile-time filtering for runtime CPU capability identifiers, letting the kernel skip impossible capabilities when configuration already excludes them.

## Important APIs/Data Structures
- Functions and entry points: `cpucap_is_possible`, `IS_ENABLED`.
- Important macros/constants: `__ASM_CPUCAPS_H`.

## Control Flow
The only function, `cpucap_is_possible()`, requires a constant capability number and then maps known caps to `IS_ENABLED(CONFIG_...)` checks. Everything else defaults to possible.

## Dependencies
- Direct header dependencies: `<asm/cpucap-defs.h>`, `<linux/types.h>`.
- Configuration gates visible in this file: `CONFIG_ARM64_BTI`, `CONFIG_ARM64_CNP`, `CONFIG_ARM64_EPAN`, `CONFIG_ARM64_ERRATUM_1742098`, `CONFIG_ARM64_ERRATUM_2645198`, `CONFIG_ARM64_ERRATUM_2658417`, `CONFIG_ARM64_ERRATUM_3194386`, `CONFIG_ARM64_ERRATUM_4193714`, ....
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Works with the broader cpufeature system so capability tables and alternative patching can prune work early.

## Risks
A bad compile-time mapping can make a real capability look impossible or vice versa, producing surprising feature mismatches.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_BTI`, `CONFIG_ARM64_CNP`, `CONFIG_ARM64_EPAN`, `CONFIG_ARM64_ERRATUM_1742098`, `CONFIG_ARM64_ERRATUM_2645198`, `CONFIG_ARM64_ERRATUM_2658417`, ..., so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
