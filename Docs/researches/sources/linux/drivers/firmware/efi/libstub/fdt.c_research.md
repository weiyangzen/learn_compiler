# Research: sources/linux/drivers/firmware/efi/libstub/fdt.c

## Purpose

This file builds and finalizes the flattened device tree handoff used by EFI stub boots on FDT-based architectures. It merges an existing or loaded DTB, injects EFI metadata and command-line state, exits boot services with the final memory map, optionally installs the runtime virtual map, and jumps to the kernel.

## Important APIs/Data Structures

- `update_fdt()` validates an input FDT or creates an empty tree, removes reserve-map entries, ensures `/chosen`, writes `bootargs`, EFI system-table and memory-map placeholders, and optionally writes `kaslr-seed`.
- `update_fdt_memmap()` patches the final EFI memory-map address, size, descriptor size, and descriptor version in place.
- `allocate_new_fdt_and_exit_boot()` owns FDT allocation, DTB source selection, memory-map/runtime-map preparation, and `ExitBootServices()`.
- `efi_boot_kernel()` calls the allocation/exit path and then `efi_enter_kernel()`.
- `get_fdt()` retrieves and validates `DEVICE_TREE_GUID` configuration-table FDTs.

## Control Flow

The file first prepares a runtime-map buffer unless `efi_novamap` is active. It accepts command-line `dtb=` only when the DTB loader is enabled and Secure Boot is disabled; otherwise it uses a firmware configuration-table DTB or creates an empty tree. It allocates a maximum-size FDT buffer, writes placeholders, exits boot services through a callback that fills both runtime descriptors and FDT memory-map fields, then calls `SetVirtualAddressMap()` if allowed. Finally it enters the kernel with the FDT address and total size.

## Dependencies

It depends on libfdt, EFI stub memory and runtime-map helpers, secure-boot detection, random bytes for KASLR seed, DTB file loading when enabled, and architecture `efi_enter_kernel()` / `efi_handle_post_ebs_state()` hooks.

## Integration Points

The generated `/chosen` properties are consumed by early architecture EFI/FDT initialization. The `SetVirtualAddressMap()` result is encoded back into runtime descriptors, including `U64_MAX` virt addresses to signal that virtual translation failed. DTB source policy integrates with Secure Boot, since unauthenticated command-line DTBs are refused when Secure Boot is active or unknown.

## Risks

This code is tightly coupled to the no-allocation window around `ExitBootServices()`. FDT size assumptions (`MAX_FDT_SIZE`) can fail with large source trees. Mishandling `SetVirtualAddressMap()` failure would leave the kernel with invalid runtime mappings. Accepting unauthenticated DTBs under Secure Boot would be a security issue, so that guard is important.

## Test/Build Signals

Build signals include libfdt-enabled EFI stub builds on FDT architectures. Boot logs indicate whether the DTB came from command line, configuration table, or an empty generated tree. Runtime validation includes `/proc/device-tree/chosen/linux,uefi-*` properties, working EFI runtime services, KASLR seed presence when enabled, and successful boot with Secure Boot plus `dtb=` ignored.
