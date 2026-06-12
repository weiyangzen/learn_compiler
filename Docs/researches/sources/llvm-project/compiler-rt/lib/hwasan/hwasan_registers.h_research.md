# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_registers.h

## Purpose
This header describes optional register capture for HWASan error reporting. It currently provides an AArch64 implementation and a fallback capability macro for other platforms.

## Important APIs/Data Structures
On AArch64, it defines `CAN_GET_REGISTERS 1`, a `Registers` struct with `uptr x[32]`, and `GetRegisters()`. Other platforms define `CAN_GET_REGISTERS 0`.

## Control Flow
`GetRegisters` uses inline assembly to store general-purpose registers into the `Registers` struct, then fills x30 and x31 from builtin return/frame addresses.

## Dependencies
It depends on sanitizer common and sanitizer platform headers. It uses architecture preprocessor checks and low-level inline assembly.

## Integration Points
`hwasan_checks.h` uses `CAN_GET_REGISTERS` on Fuchsia to report mismatches directly with register state. `hwasan_report.cpp` can print captured register frames.

## Risks
Inline assembly must preserve the reporting context accurately and avoid clobbering state unexpectedly. Non-AArch64 platforms do not get this direct register-capture path from this header.

## Test/Build Signals
AArch64 builds validate assembly constraints. Reports that include register state validate captured register layout and print compatibility.
