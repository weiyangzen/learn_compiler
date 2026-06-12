# Research: sources/libunwind/include/tdep-riscv/jmpbuf.h

## Purpose
Defines Linux RISC-V `jmp_buf` offsets used by libunwind, with explicit conditioning on XLEN and floating-point ABI.

## Important APIs/Data Structures
- `JB_SP` and `JB_RP` define stack and return pointer slots.
- For `__riscv_xlen == 64` and `__riscv_float_abi_double`, `JB_MASK_SAVED` and `JB_MASK` are defined from glibc-documented offsets.
- Unsupported float ABI or address-size combinations trigger `#error`.

## Control Flow
Compile-time control flow selects supported combinations and rejects everything else.

## Dependencies
- Linux-only via `#if defined __linux__`.
- Requires `__riscv_xlen` and `__riscv_float_abi_double` configuration macros from the toolchain.

## Integration Points
- Included through the generic `tdep/jmpbuf.h` dispatcher on RISC-V.
- Used by jump-buffer-aware unwind paths and thread-library integration.

## Risks
- Support is intentionally narrow; non-double-float ABI or 32-bit RISC-V are unimplemented.
- Because the layout is tied to glibc internals, libc changes could invalidate the offsets.

## Test/Build Signals
- Build signal: supported RISC-V Linux configurations compile; unsupported ones fail immediately.
- Runtime signal: saved SP/RP and signal-mask state read back correctly from `jmp_buf`.
