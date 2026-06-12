# Research: sources/linux/arch/s390/boot/boot.h

## Purpose
This is the central private header for the s390 decompressor and boot loader. It defines the boot-facing view of the decompressed kernel image, declares the early boot service surface, and standardizes logging, panic handling, and address translation helpers used across the boot subset.

## Important APIs/Data Structures
The key data structure is struct vmlinux_info, which carries offsets and sizes for the decompressed image, GOT, page-table roots, alternative tables, stack protector ranges, and optional KASAN shadow anchors. The header also exposes the boot service API: memory discovery/allocation functions, IPL report and parameter helpers, randomization helpers, virtual-memory setup, boot_printk, stack tracing, and jump_to_kernel. Important macros include boot_emerg through boot_debug, boot_panic, vmlinux, and the __kernel_va/__kernel_pa/__identity_va/__identity_pa translation helpers.

## Control Flow
Most of the file is declarative. Runtime behavior is limited to the inline intersects helper and the boot_panic macro path, which emits a message, prints a stack trace from the current frame, prints a halt banner, and enters disabled wait.

## Dependencies
It depends on linux types and printk definitions plus asm physmem_info and asm stacktrace types. It also assumes a large set of linker-provided symbols, lowcore layout knowledge, and KASLR state variables supplied elsewhere in the boot image.

## Integration Points
Nearly every boot source in this subset includes it, and the linker script exports symbols that match its extern declarations. The struct vmlinux_info layout must stay synchronized with the .vmlinux.info payload and with startup.c, vmem.c, and the address-adjustment code that rewrites offsets during KASLR relocation.

## Risks
This header is a high-coupling point: a field reorder in struct vmlinux_info or a stale extern declaration can silently break relocation, paging, stack protector setup, or alternative patching. The address-translation macros also assume the KASLR and identity-base globals are already correct, so misuse before initialization would corrupt memory accesses.

## Test/Build Signals
This file has no standalone tests. Build health is inferred from broad compile coverage across the boot directory, from linker success against the declared symbols, and from successful runtime progression through startup_kernel, setup_vmem, and the final jump to the decompressed entry point.
