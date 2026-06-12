# Research: sources/linux/arch/x86/kernel/machine_kexec_64.c

## Purpose
This file implements the x86_64 machine-specific kexec transition layer. It builds identity-mapped page tables for the new kernel handoff, maps extra firmware/resource regions needed after the switch, prepares the relocation/control code page, applies purgatory relocations for file-based kexec, and manages crash-kernel memory protection and encrypted-memory page state.

## Important APIs/data structures
- Page-table/mapping helpers:
  - `init_pgtable()`
  - `init_transition_pgtable()`
  - `map_efi_systab()`
  - `map_acpi_tables()`
  - `map_mmio_serial()`
  - `free_transition_pgtable()`
- Transition helpers:
  - `load_segments()`
  - `prepare_debug_idt()`
  - `machine_kexec_prepare()`
  - `machine_kexec_cleanup()`
  - `machine_kexec()`
- File-kexec support:
  - `kexec_file_loaders[]`
  - `arch_kexec_apply_relocations_add()`
  - `arch_kimage_file_post_load_cleanup()`
- Crash/memory-protection helpers:
  - `arch_kexec_protect_crashkres()`
  - `arch_kexec_unprotect_crashkres()`
  - `arch_kexec_post_alloc_pages()`
  - `arch_kexec_pre_free_pages()`

## Control flow
`machine_kexec_prepare()` allocates and populates a 64-bit identity map covering existing RAM mappings, all kexec segments, EFI system/config tables, ACPI tables, optional MMIO serial debug regions, and a special mapping that keeps the control page reachable at its starting virtual address during the transition. It copies the relocation stub into the control page, prepares a debug IDT, stores global control/table physical addresses, and makes the control page read-only executable. `machine_kexec()` then disables interrupts, breakpoints, and CET, optionally restores legacy IRQ mode for context-preserving jumps, computes the in-page relocation function pointer, collects flags such as preserve-context and cache incoherency, force-loads data segments, and jumps into the relocation stub. The file also handles ELF relocation application for purgatory in file-based kexec, plus crash-kernel page protections and host-memory-encryption transitions on allocated/free pages.

## Dependencies
- Generic kexec core, file-loader infrastructure, and purgatory format.
- x86 page-table creation helpers and firmware/iomem walkers.
- EFI, ACPI, crash dump, memory encryption, and optional serial debug state.
- External relocation stub symbols such as `__relocate_kernel_start`/`end`.

## Integration points
- Hosts the `kexec_bzImage64_ops` loader list for file-based x86_64 kexec.
- Bridges generic kexec image state to low-level relocation code.
- Coordinates with crash dump logic and SME/SEV/TDX memory-encryption behavior.

## Risks
- The identity map must cover every memory region the transition or next kernel needs before normal paging comes up; missing firmware mappings can break the next kernel early.
- Some TDX-capable platforms are explicitly rejected due to partial-write machine-check errata.
- Transition code ordering is delicate: after `load_segments()` the code avoids normal function calls because GS/per-CPU assumptions are no longer valid.
- Purgatory relocation application rejects unsupported or overflowing relocations, which can make loader failures architecture-specific.

## Test/build signals
- Build coverage spans normal kexec, `CONFIG_KEXEC_FILE`, crash dump, EFI/ACPI, and memory-encryption configurations.
- Runtime validation includes successful normal and crash kexec, correct file-loader relocation behavior, and preserved access to EFI/ACPI state in the next kernel.
- Logs can reveal rejected TDX platforms, mapped debug serial windows, and relocation failures.
