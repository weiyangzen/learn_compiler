# Research: sources/linux/drivers/firmware/efi/libstub/efi-stub-entry.c

## Purpose
This file implements the generic EFI PE entry point used by ARM, ARM64, RISC-V, and LoongArch kernel EFI stubs. It validates the EFI system table, obtains loaded-image information, handles the command line, prepares the kernel image, calls common stub setup, and releases temporary allocations on return.

## Important APIs/Data Structures
Important APIs are `efi_pe_entry()`, `alloc_primary_display()`, and the local `kernel_image_addr()` helper. Key data includes `kernel_image_offset`, EFI loaded image protocol data, command-line pointer, image/reserve address-size pairs, and the global `efi_system_table`.

## Control Flow
`efi_pe_entry()` stores the system table, verifies its signature, opens `LOADED_IMAGE_PROTOCOL`, calls `efi_handle_cmdline()`, logs boot start, delegates architecture-specific image handling to `handle_kernel_image()`, computes the kernel image offset, calls `efi_stub_common()`, and frees image/reserve allocations before returning the EFI status.

## Dependencies
Dependencies include EFI boot service protocol calls, architecture-specific `handle_kernel_image()`, generic command-line and stub common helpers, sysfb primary display storage, and stub allocation/free helpers.

## Integration Points
The PE/COFF header points firmware to `efi_pe_entry()` for generic stub architectures. `alloc_primary_display()` provides a handoff location for framebuffer data when sysfb or EFI early console support is enabled.

## Risks
The entry path runs before normal kernel services and must use EFI/stub helpers only. If `efi_stub_common()` does not transfer control and returns, temporary allocations are freed; successful boot paths generally do not return. `kernel_image_offset` must be correct for symbols accessed after relocation.

## Test/Build Signals
Build is selected by `CONFIG_EFI_GENERIC_STUB`. Runtime signals include `Booting Linux Kernel...`, successful command-line handling, architecture image relocation, and boot handoff through `efi_stub_common()` on each generic-stub architecture.
