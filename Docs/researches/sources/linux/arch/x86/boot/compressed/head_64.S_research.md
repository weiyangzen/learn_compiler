# Research: sources/linux/arch/x86/boot/compressed/head_64.S

## Purpose
This file implements the 64-bit-capable compressed-kernel entry path. It supports both the 32-bit ABI entry and the native 64-bit entry, handles long-mode transition, optional SEV setup, optional paging-level reconfiguration, relocation of the decompressor, staged IDT installation, identity-map initialization, and the final jump into the extracted kernel.

## Important APIs/Data Structures
- Entry points: `startup_32` and `startup_64`.
- Key local labels/functions: `.Lon_kernel_cs`, `.Lrelocated`, `.Lno_longmode`.
- Static data: `gdt64`, `gdt`, `boot_idt_desc`, `boot_idt`, `boot_stack`, `pgtable`, and `top_pgtable`.
- External calls include `verify_cpu`, `load_stage1_idt`, `sev_enable`, `configure_5level_paging`, `load_stage2_idt`, `initialize_identity_maps`, and `extract_kernel`.

## Control Flow
- The 32-bit entry computes load delta, sets up a GDT, optionally sets SEV encryption bits, builds an initial 4 GiB page table, enables PAE and long mode, and far-returns into 64-bit mode.
- The 64-bit entry normalizes segments, computes the decompressed target address, sets up a relocated stack, reloads a GDT containing 32-bit segments, and preserves `boot_params` in `%r15`.
- It installs stage-1 IDT handling, optionally enables SEV support, trims CR4, and calls `configure_5level_paging`.
- It relocates the compressed image to the safe end-of-buffer position, reloads GDT from the relocated copy, jumps to `.Lrelocated`, clears BSS, installs stage-2 IDT handling, initializes identity maps, calls `extract_kernel`, and jumps to the returned kernel entry with `%rsi` restored to `boot_params`.
- If `verify_cpu` fails, `.Lno_longmode` halts forever.

## Dependencies
- Depends on many low-level asm headers, boot parameter offsets, MSR constants, trap numbers, and the included `verify_cpu.S`.
- SEV-related paths depend on `CONFIG_AMD_MEM_ENCRYPT`.

## Integration Points
- This is the central assembly spine for the 64-bit compressed boot path.
- It hands off to `idt_64.c`, `ident_map_64.c`, encryption helpers, and the decompressor C core.
- The symbol layout extracted by build rules such as `zoffset.h` generation depends on this file’s exported labels.

## Risks
- It mixes architectural mode transitions, relocation, paging, exception handling, and security-encryption setup; regressions here are catastrophic and early.
- The split between stage-1 and stage-2 IDT handling reflects real dependency cycles around GHCB and page faults; simplifying it incorrectly would break encrypted guests.
- Because both 32-bit and 64-bit bootloader entry modes are supported, testing only one path is insufficient.

## Test/Build Signals
- Build signal is successful assembly/linking into the compressed image with the expected symbols present.
- Runtime signals include boot from both 32-bit and 64-bit loaders, correct long-mode entry, SEV guest survival, and successful decompression/handoff.
