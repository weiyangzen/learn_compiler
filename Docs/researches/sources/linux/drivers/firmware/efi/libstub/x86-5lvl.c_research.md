# Research: sources/linux/drivers/firmware/efi/libstub/x86-5lvl.c

## Purpose

This file prepares and performs x86 transitions between 4-level and 5-level paging inside the EFI stub. It allocates a low trampoline, patches it, adjusts memory protections, and toggles CR4.LA57 when needed before entering the kernel.

## Important APIs/Data Structures

- Global `efi_no5lvl` is set by the `no5lvl` command-line option.
- `efi_setup_5level_paging()` detects 64-bit LA57 support, allocates low memory for trampoline code and a page table, copies `trampoline_32bit_src`, patches the long-jump immediate, and makes the trampoline executable.
- `efi_5level_switch()` decides whether LA57 must be toggled, prepares a 32-bit-addressable CR3 root, loads a small GDT, and calls the trampoline.
- Static `gdt` contains 32-bit and 64-bit code descriptors.

## Control Flow

Setup is done early while boot services can allocate below 4 GiB. The actual switch runs after `sev_enable()` and before kernel entry, comparing desired LA57 state with current CR4. Enabling LA57 creates a new top-level table pointing at the existing hierarchy; disabling uses or copies the existing lower root. The trampoline temporarily leaves long mode constraints to modify paging state safely.

## Dependencies

It depends on x86 CPUID/CR/GDT helpers, trampoline symbols from x86 boot code, EFI allocation helpers, and `efi_adjust_memory_range_protection()` from `x86-stub.c`.

## Integration Points

The x86 EFI entry calls setup before decompression and switch immediately before jumping to the decompressed kernel. It integrates with command-line parsing through `efi_no5lvl` and with memory protection code so firmware NX/RO attributes do not block trampoline execution.

## Risks

This is a high-risk CPU-mode transition. The trampoline and root page table must be below 4 GiB, patched correctly, and executable. GDT contents must match the trampoline's far jump assumptions. Incorrect LA57 state would crash before the kernel can diagnose it.

## Test/Build Signals

Build signals require x86 EFI 64-bit configurations with trampoline symbols. Runtime validation includes booting LA57-capable and non-LA57 CPUs, `no5lvl`, firmware that already enabled LA57, and firmware with restrictive memory attributes.
