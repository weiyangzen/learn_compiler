# Research: sources/linux/arch/riscv/include/asm/extable.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `fixup_exception`, `ex_handler_bpf`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `fixup_exception`, `ex_handler_bpf`.
- Important data shapes include structs `struct exception_table_entry`, `struct pt_regs`.
- Notable macros/constants: `_ASM_RISCV_EXTABLE_H`, `ARCH_HAS_RELATIVE_EXTABLE`, `swap_ex_entry_fixup`.

## Control Flow
This file exposes behavior through helpers such as `fixup_exception`, `ex_handler_bpf`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_EXTABLE_H, ifdef  CONFIG_MMU, if  defined(CONFIG_BPF_JIT) && defined(CONFIG_ARCH_RV64I).

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_MMU`, `CONFIG_BPF_JIT`, `CONFIG_ARCH_RV64I`.

## Integration Points
Integration happens through callers of `fixup_exception`, `ex_handler_bpf`; type contracts like `struct exception_table_entry`, `struct pt_regs`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_MMU`, `CONFIG_BPF_JIT`, `CONFIG_ARCH_RV64I`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `fixup_exception`, `ex_handler_bpf`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
