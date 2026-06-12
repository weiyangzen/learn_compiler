# Research: sources/libunwind/src/riscv/unwind_i.h

## Purpose
Internal interface header for the RISC-V backend. It binds public RISC-V definitions to libunwind internals and standardizes architecture-specific symbol aliases.

## Important APIs/Data Structures
Important items are aliases `riscv_lock`, `riscv_local_resume`, `riscv_local_addr_space_init`, and the arch-specific `setcontext` alias `UNW_ARCH_OBJ(setcontext)`, plus declarations for the local init/resume hooks.

## Control Flow
No runtime logic; it keeps symbol naming and prototypes consistent across the backend.

## Dependencies
Depends on `<memory.h>`, `<stdint.h>`, `libunwind-riscv.h`, and `libunwind_i.h`.

## Integration Points
Included across the RISC-V backend, especially by local init/resume code and assembly restore support.

## Risks
Main risk is interface mismatch between declared aliases/prototypes and their implementations.

## Test/Build Signals
Strong build signal because alias/prototype issues surface quickly during compilation or linking.
