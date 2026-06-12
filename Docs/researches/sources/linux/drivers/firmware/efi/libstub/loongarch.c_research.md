# Research: sources/linux/drivers/firmware/efi/libstub/loongarch.c

## Purpose

This file implements the LoongArch EFI kernel handoff after the image has been prepared. It validates platform support, synchronizes executable image cache state, exits boot services, installs the runtime virtual map, configures direct mapping windows, and calls the LoongArch kernel entry.

## Important APIs/Data Structures

- `check_platform_features()` currently returns success.
- `efi_cache_sync_image()` issues `ibar 0` for instruction synchronization.
- `exit_boot_func()` populates the runtime-map copy through `efi_get_virtmap()`.
- Weak `kernel_entry_address()` derives the entry from the image header when no strong implementation is linked.
- `efi_boot_kernel()` performs the final LoongArch handoff with `kernel_entry_t(bool efi, unsigned long cmdline, unsigned long systab)`.

## Control Flow

The boot function allocates a runtime-map buffer, forces `efi_novamap` false, exits boot services with a callback that builds runtime descriptors, calls `SetVirtualAddressMap()`, programs the four DMW CSR windows, resolves the real kernel entry, and invokes it with EFI flag, command-line pointer, and EFI system table pointer.

## Dependencies

It depends on LoongArch CSR/address-space macros, common EFI virtual-map allocation, `efi_exit_boot_services()`, runtime service calls, and the entry-address helper declared in `loongarch-stub.h`.

## Integration Points

This file is the architecture-specific target of `efi_stub_common()` for LoongArch. The runtime map it installs is later used by kernel EFI runtime support, and the command-line pointer comes from the common command-line conversion path.

## Risks

Failure after `ExitBootServices()` is difficult to recover from, especially if `SetVirtualAddressMap()` fails because the code does not perform a fallback handoff like FDT code does. Direct mapping CSR programming must match the kernel's expectations. Cache synchronization is minimal and architecture-specific.

## Test/Build Signals

Build signals include LoongArch EFI configurations. Runtime tests should verify EFI boot, valid command-line handoff, working EFI runtime services, and correct behavior when firmware has runtime descriptors requiring virtual mapping.
