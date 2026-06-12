# Research: sources/linux/drivers/firmware/efi/libstub/riscv.c

## Purpose

This file implements RISC-V platform validation and final EFI-to-kernel entry. It discovers the boot hart ID from the RISC-V EFI boot protocol or FDT, provides a zboot-compatible entry offset fallback, disables the MMU, and jumps to the kernel.

## Important APIs/Data Structures

- `get_boot_hartid_from_fdt()` reads `/chosen/boot-hartid` as 32-bit or 64-bit FDT data.
- `get_boot_hartid_from_efi()` uses `RISCV_EFI_BOOT_PROTOCOL_GUID`.
- `check_platform_features()` requires one of those hart-ID sources.
- Weak `stext_offset()` returns zero for zboot images that branch via the image header.
- `efi_enter_kernel()` computes the entry, clears `CSR_SATP`, and calls the kernel with `(hartid, fdt)`.

## Control Flow

Platform checking first tries the EFI boot protocol, then falls back to the firmware DTB. Final entry adds `stext_offset()` to the supplied entrypoint, disables address translation, and branches with the calling convention expected by RISC-V Linux startup.

## Dependencies

It depends on libfdt, EFI config-table lookup, RISC-V CSR helpers, unaligned FDT reads, and the boot protocol structure declared in `efistub.h`.

## Integration Points

The common stub calls `check_platform_features()` before doing expensive setup and `efi_enter_kernel()` after FDT construction and boot-service exit. The boot hart ID becomes the kernel's first argument, so this file bridges firmware boot metadata into architecture startup.

## Risks

A missing or malformed hart ID is fatal. The FDT fallback depends on a valid configuration-table DTB before the stub creates its final FDT. Disabling the MMU assumes the entry address and FDT are reachable in the expected physical addressing mode.

## Test/Build Signals

Build signals include RISC-V EFI and zboot configurations. Runtime tests should cover EFI boot protocol presence, FDT-only hart ID, 32-bit and 64-bit hart properties, and successful entry with MMU disabled.
