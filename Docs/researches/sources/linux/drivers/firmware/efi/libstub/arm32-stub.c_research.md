# Research: sources/linux/drivers/firmware/efi/libstub/arm32-stub.c

## Purpose
This file implements ARM 32-bit EFI stub platform checks, CPU entry-state recording, and decompressed kernel placement. It prepares information the runtime kernel can inspect after `ExitBootServices()`.

## Important APIs/Data Structures
Important APIs are `check_platform_features()`, `efi_handle_post_ebs_state()`, and `handle_kernel_image()`. Key state is `struct efi_arm_entry_state *efi_entry_state`, installed via `LINUX_EFI_ARM_CPU_STATE_TABLE_GUID`, and CPU register values CPSR/SCTLR captured before and after `ExitBootServices()`.

## Control Flow
`check_platform_features()` reads CPU mode/MMU state, allocates and installs the CPU state config table, and rejects LPAE kernels on CPUs without required MMFR0 support. `efi_handle_post_ebs_state()` records post-EBS state. `handle_kernel_image()` allocates low memory for the uncompressed kernel, accounts for `TEXT_OFFSET` slack and 16 MiB physical alignment, frees unused allocation pieces, and returns image/reservation addresses.

## Dependencies
Dependencies include ARM system-register reads, EFI boot services, ARM LPAE feature macros, stub allocation helpers, and decompressor layout constants such as `TEXT_OFFSET`, `MAX_UNCOMP_KERNEL_SIZE`, and `EFI_PHYS_ALIGN`.

## Integration Points
Generic EFI stub entry code calls these architecture hooks while booting an ARM kernel. The installed CPU state table can be parsed by later kernel code for diagnostics or runtime decisions.

## Risks
Incorrect kernel placement can break decompressor assumptions. LPAE feature checks must run before boot continues. If installing the config table fails, allocated state must be freed and the boot should stop with an EFI error.

## Test/Build Signals
Build is selected by `CONFIG_ARM` in `libstub/Makefile`. Runtime signals include EFI log messages showing entry mode/MMU state, successful boot on supported CPUs, rejection on unsupported LPAE hardware, and correct kernel image address alignment.
