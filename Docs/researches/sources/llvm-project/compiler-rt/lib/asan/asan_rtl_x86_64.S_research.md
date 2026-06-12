# Research: sources/llvm-project/compiler-rt/lib/asan/asan_rtl_x86_64.S

## Purpose
`asan_rtl_x86_64.S` implements x86_64 assembly fast paths for ASan memory access checks when a constant shadow offset is available. These callbacks reduce overhead for compiler-generated checks that pass the checked address in a known register.

## Important APIs/Data Structures
- Macro families generate hidden functions named `__asan_check_<REG>_<load|store>_<add>_<size>`.
- Generated sizes cover 1, 2, 4, 8, and 16-byte load/store checks.
- Shadow lookup uses `ASAN_SHADOW_OFFSET_CONST` and the `addr >> 3` mapping.
- Failure paths jump to `__asan_report_load<size>_asm` or `__asan_report_store<size>_asm`.

## Control Flow
For 1, 2, and 4-byte accesses, the code loads the shadow byte, returns if zero, then compares the access end offset inside the 8-byte granule against the shadow value. For 8 and 16-byte accesses, any nonzero shadow byte/word fails directly. On failure, the original checked register value is moved to `%rdi` as the first argument and control jumps to the assembly report wrapper.

## Dependencies
The file depends on `asan_mapping.h` for shadow constants and sanitizer assembly/platform macros. It is compiled only for `__x86_64__` with `ASAN_SHADOW_OFFSET_CONST`.

## Integration Points
- Compiler instrumentation can emit calls to these register-specialized check functions for fast address validation.
- `asan_rtl_static.cpp` supplies `_asm` report wrappers that bridge to normal ASan report functions.
- The generated functions are hidden and placed into individual text sections for linker handling.

## Risks
- R10 and R11 are scratch registers used internally and intentionally have no generated callbacks; compiler codegen must honor that contract.
- The fast path assumes the standard 8-byte granule mapping (`shr $0x3`); it is not suitable for incompatible mapping modes.
- Large constant shadow offsets require a different instruction sequence via `movabsq`.

## Test/Build Signals
- x86_64 constant-shadow builds should assemble and expose hidden check symbols for all supported registers except R10/R11.
- Runtime tests should force failures for 1/2/4-byte partial granules and 8/16-byte poisoned granules.
- Link tests should verify `_asm` report targets resolve in static and dynamic runtime layouts.
