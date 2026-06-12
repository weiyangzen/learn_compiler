# Research: sources/libunwind/src/riscv/asm.h

## Purpose
Centralizes ABI-dependent assembly macros for RISC-V context save/restore code. It abstracts over XLEN and FLEN so one assembly source can target multiple ABI widths.

## Important APIs/Data Structures
Important definitions are `STORE`, `LOAD`, `SZREG`, `STORE_FP`, `LOAD_FP`, and `SZFREG`, chosen from `__riscv_xlen` and `__riscv_flen`.

## Control Flow
Pure preprocessor control flow: choose integer load/store width from XLEN, then choose floating-point save/restore width from FLEN, otherwise fail with `#error`.

## Dependencies
Consumed by assembly sources together with `offsets.h`; there are no runtime dependencies.

## Integration Points
Shared dependency of `getcontext.S` and `setcontext.S`, keeping their width-specific instruction choices in one place.

## Risks
Main risk is unsupported ABI combinations or stale assumptions about XLEN/FLEN support.

## Test/Build Signals
Build signal is explicit because unsupported widths trigger `#error`. Runtime signal is correct context save/restore on the compiled ABI.
