# Research: sources/linux/arch/riscv/include/asm/bug.h

## Purpose
This header provides debugging, tracing, and trap support for the RISC-V Linux port, with its visible interface centered on `__show_regs`, `die`, `do_trap`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `__show_regs`, `die`, `do_trap`.
- Important data shapes include structs `struct pt_regs`, `struct task_struct`.
- Notable macros/constants: `_ASM_RISCV_BUG_H`, `__INSN_LENGTH_MASK`, `__INSN_LENGTH_32`, `__COMPRESSED_INSN_MASK`, `__BUG_INSN_32`, `__BUG_INSN_16`, `GET_INSN_LENGTH`, `__BUG_ENTRY_ADDR`, `__BUG_ENTRY_FILE`, `__BUG_ENTRY`, `ARCH_WARN_ASM`, `__BUG_FLAGS`.

## Control Flow
This file exposes behavior through helpers such as `__show_regs`, `die`, `do_trap`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_BUG_H, ifdef  CONFIG_GENERIC_BUG_RELATIVE_POINTERS, ifdef  CONFIG_DEBUG_BUGVERBOSE, ifdef  CONFIG_GENERIC_BUG.

## Dependencies
- Direct includes: `linux/compiler.h`, `linux/const.h`, `linux/types.h`, `asm/asm.h`, `asm-generic/bug.h`.
- Important build-time gates: `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_DEBUG_BUGVERBOSE`, `CONFIG_GENERIC_BUG`.

## Integration Points
Integration happens through callers of `__show_regs`, `die`, `do_trap`; neighbor headers such as `linux/compiler.h`, `linux/const.h`, `linux/types.h`, `asm/asm.h`, `asm-generic/bug.h`; type contracts like `struct pt_regs`, `struct task_struct`. In practice this places the file inside the RISC-V debugging, tracing, and trap support layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_DEBUG_BUGVERBOSE`, `CONFIG_GENERIC_BUG`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `__show_regs`, `die`, `do_trap`.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
