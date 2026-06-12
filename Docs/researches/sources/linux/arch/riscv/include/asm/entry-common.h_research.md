# Research: sources/linux/arch/riscv/include/asm/entry-common.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `arch_exit_to_user_mode_prepare`, `handle_misaligned_load`, `handle_misaligned_store`, `handle_page_fault`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_exit_to_user_mode_prepare`, `handle_misaligned_load`, `handle_misaligned_store`, `handle_page_fault`, `handle_break`, `handle_user_cfi_violation`.
- Important data shapes include structs `struct pt_regs`.
- Notable macros/constants: `_ASM_RISCV_ENTRY_COMMON_H`, `arch_exit_to_user_mode_prepare`.

## Control Flow
This file exposes behavior through helpers such as `arch_exit_to_user_mode_prepare`, `handle_misaligned_load`, `handle_misaligned_store`, `handle_page_fault`, `handle_break`, `handle_user_cfi_violation`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_ENTRY_COMMON_H, ifdef  CONFIG_RISCV_MISALIGNED.

## Dependencies
- Direct includes: `asm/stacktrace.h`, `asm/thread_info.h`, `asm/vector.h`.
- Important build-time gates: `CONFIG_RISCV_MISALIGNED`.

## Integration Points
Integration happens through callers of `arch_exit_to_user_mode_prepare`, `handle_misaligned_load`, `handle_misaligned_store`, `handle_page_fault`, `handle_break`; neighbor headers such as `asm/stacktrace.h`, `asm/thread_info.h`, `asm/vector.h`; type contracts like `struct pt_regs`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_MISALIGNED`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `arch_exit_to_user_mode_prepare`, `handle_misaligned_load`, `handle_misaligned_store`, `handle_page_fault`, `handle_break`, `handle_user_cfi_violation`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
