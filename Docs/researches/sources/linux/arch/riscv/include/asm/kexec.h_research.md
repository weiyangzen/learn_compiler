# Research: sources/linux/arch/riscv/include/asm/kexec.h

## Purpose
This header provides kernel entry and binary interface support for the RISC-V Linux port, with its visible interface centered on `crash_setup_regs`, `riscv_crash_save_regs`, `arch_kexec_apply_relocations_add`, `arch_kimage_file_post_load_cleanup`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `crash_setup_regs`, `riscv_crash_save_regs`, `arch_kexec_apply_relocations_add`, `arch_kimage_file_post_load_cleanup`, `load_extra_segments`.
- Important data shapes include structs `struct pt_regs`, `struct kimage_arch`, `struct kexec_file_ops`, `struct purgatory_info`, `struct kimage`.
- Notable macros/constants: `_RISCV_KEXEC_H`, `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, `ARCH_HAS_KIMAGE_ARCH`, `arch_kexec_apply_relocations_add`, `arch_kimage_file_post_load_cleanup`.

## Control Flow
This file exposes behavior through helpers such as `crash_setup_regs`, `riscv_crash_save_regs`, `arch_kexec_apply_relocations_add`, `arch_kimage_file_post_load_cleanup`, `load_extra_segments`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _RISCV_KEXEC_H, ifdef  CONFIG_KEXEC_FILE.

## Dependencies
- Direct includes: `asm/page.h`.
- Important build-time gates: `CONFIG_KEXEC_FILE`.

## Integration Points
Integration happens through callers of `crash_setup_regs`, `riscv_crash_save_regs`, `arch_kexec_apply_relocations_add`, `arch_kimage_file_post_load_cleanup`, `load_extra_segments`; neighbor headers such as `asm/page.h`; type contracts like `struct pt_regs`, `struct kimage_arch`, `struct kexec_file_ops`, `struct purgatory_info`, `struct kimage`. In practice this places the file inside the RISC-V kernel entry and binary interface support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_KEXEC_FILE`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `crash_setup_regs`, `riscv_crash_save_regs`, `arch_kexec_apply_relocations_add`, `arch_kimage_file_post_load_cleanup`, `load_extra_segments`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
