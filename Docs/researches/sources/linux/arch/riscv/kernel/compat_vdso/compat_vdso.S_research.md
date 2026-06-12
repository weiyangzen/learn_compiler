# Research: sources/linux/arch/riscv/kernel/compat_vdso/compat_vdso.S

## Purpose
Wraps the generic RISC-V VDSO embedding assembly so the build emits a distinct compat VDSO image with compat-specific start/end symbols and path.

## Important APIs/Data Structures
- Redefines `vdso_start` and `vdso_end` to `compat_vdso_start` and `compat_vdso_end`.
- Sets `__VDSO_PATH` to the compat shared object.
- Includes `../vdso/vdso.S`, which provides the real embedding logic.

## Control Flow
This file has no standalone runtime flow. It configures macro names and then reuses the generic VDSO embedding implementation.

## Dependencies
Depends entirely on the shared `arch/riscv/kernel/vdso/vdso.S` implementation and the built `compat_vdso.so`.

## Integration Points
Creates the compat image symbols that the rest of the architecture code can reference separately from the native VDSO.

## Risks
- Any drift between the wrapper macros and the generic VDSO implementation would produce misnamed symbols or an incorrect embedded path.

## Test/Build Signals
- Its only build signal is successful inclusion into the compat VDSO object path driven by the local Makefile.
