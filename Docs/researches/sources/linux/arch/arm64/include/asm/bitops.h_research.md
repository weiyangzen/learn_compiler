# Research: sources/linux/arch/arm64/include/asm/bitops.h

## Purpose
Acts as the arm64 bit-operations shim, selecting generic bitops implementations and exposing them only through `<linux/bitops.h>`.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_BITOPS_H`.

## Control Flow
There is no runtime control flow in this header. Its main gate is the direct-include check that rejects inclusion outside the generic bitops wrapper.

## Dependencies
- Direct header dependencies: `<linux/compiler.h>`, `<asm-generic/bitops/builtin-__ffs.h>`, `<asm-generic/bitops/builtin-ffs.h>`, `<asm-generic/bitops/builtin-__fls.h>`, `<asm-generic/bitops/builtin-fls.h>`, `<asm-generic/bitops/ffz.h>`, `<asm-generic/bitops/fls64.h>`, `<asm-generic/bitops/sched.h>`, ....
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Its value comes from include composition: builtin find-first/find-last helpers, atomic and non-atomic bitops, lock-oriented helpers, endianness helpers, and ext2 bit setting all become the arm64 bitops surface through this header.

## Risks
Because this is an include aggregator, accidental direct inclusion or wrong generic header selection can alter many callers at once without obvious local changes.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. The header contains direct-include restrictions, which act as an immediate build-time guard against misuse.
