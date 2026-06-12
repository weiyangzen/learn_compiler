# Research: sources/linux/drivers/firmware/efi/libstub/efi-stub.c

## Purpose

This shared ARM/ARM64/RISC-V EFI stub implementation coordinates common pre-kernel setup: primary display capture, command-line handling, runtime virtual-map construction, reset attack mitigation, initrd and random-seed table installation, memory-reserve table installation, and final delegation to the architecture-specific kernel boot function.

## Important APIs/Data Structures

- `efi_handle_cmdline()` converts EFI LoadOptions, parses stub-relevant options, and optionally parses `CONFIG_CMDLINE`.
- `efi_stub_common()` is the shared high-level flow for non-x86 stubs and zboot payload handoff.
- `efi_alloc_virtmap()` allocates a buffer sized for runtime descriptors that will be passed to `SetVirtualAddressMap()`.
- `efi_get_virtmap()` fills `virt_addr` fields for `EFI_MEMORY_RUNTIME` descriptors and copies them into a runtime-only map.
- `setup_primary_display()` wraps `alloc_primary_display()`, `efi_setup_graphics()`, and architecture-specific `free_primary_display()`.

## Control Flow

The common entry first validates platform features, records display information, retrieves TPM/CC logs, enables reset attack mitigation, loads initrd, installs random seed data, forces `efi_novamap` if firmware does not support `SetVirtualAddressMap()`, installs a Linux memreserve table, and calls `efi_boot_kernel()`. Runtime mapping generation either applies a flat offset mapping or assigns low virtual ranges with 64 KiB/2 MiB alignment choices before copying runtime descriptors.

## Dependencies

It depends on shared helpers in `efi-stub-helper.c`, graphics support in `gop.c`, primary-display allocation, random and TPM helpers, configuration-table lookup, and architecture-provided `check_platform_features()`, `efi_boot_kernel()`, and optional `free_primary_display()`.

## Integration Points

This file is the central integration point for ARM, ARM64, RISC-V, and zboot paths that use FDT-style handoff rather than x86 `boot_params`. Its runtime virtual map is consumed by `fdt.c` or LoongArch/RISC-V code before `SetVirtualAddressMap()`, and its memreserve/random/initrd config tables are later consumed by EFI core initialization.

## Risks

The virtual-address allocator must stay compatible with kernels using different page sizes and with kexec, so alignment changes are risky. `efi_novamap` changes the contract by leaving runtime descriptors with physical-address-style mappings. Primary-display setup is optional but must be freed correctly on failure and after `efi_boot_kernel()` returns unexpectedly.

## Test/Build Signals

Successful builds require architecture stubs to provide the weak/required hooks declared in `efistub.h`. Boot logs should show platform checks, initrd/random/eventlog setup, and any `SetVirtualAddressMap()` support fallback. Runtime validation includes checking EFI runtime services availability after boot and sysfb/efifb registration when GOP is present.
