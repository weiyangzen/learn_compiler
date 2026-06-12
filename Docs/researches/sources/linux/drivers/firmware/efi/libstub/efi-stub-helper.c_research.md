# Research: sources/linux/drivers/firmware/efi/libstub/efi-stub-helper.c

## Purpose

This file provides cross-architecture EFI stub helpers for option parsing, command-line conversion, measured boot events, initrd discovery/loading, ExitBootServices sequencing, configuration-table lookup, keyboard waits, and image permission remapping. It is the shared glue that lets architecture stubs interact with UEFI boot services while preserving the handoff data Linux needs after firmware services are gone.

## Important APIs/Data Structures

- Global boot knobs include `efi_nochunk`, `efi_nokaslr`, `efi_novamap`, `efi_mem_encrypt`, and private flags for initrd, soft-reserve, and early PCI DMA behavior.
- `efi_parse_options()` understands kernel options such as `nokaslr`, `quiet`, `noinitrd`, `no5lvl`, `mem_encrypt=`, `efi=nochunk/novamap/nosoftreserve/debug`, and `video=efifb:*`.
- `efi_convert_cmdline()` converts UTF-16 `LOADED_IMAGE::LoadOptions` to UTF-8/ASCII-sized kernel command lines and measures load options.
- `efi_measure_tagged_event()` builds TCG2 or CC tagged events for initrd/load-options measurements.
- `efi_exit_boot_services()` owns the spec-required memory-map retrieval, callback, `ExitBootServices()`, and one retry on stale map keys.
- `efi_load_initrd()` publishes a `struct linux_efi_initrd` through `LINUX_EFI_INITRD_MEDIA_GUID`.
- `efi_remap_image()` uses `EFI_MEMORY_ATTRIBUTE_PROTOCOL` to mark code read-only/executable and data non-executable.

## Control Flow

The command line is copied into a pool buffer, split with `next_arg()`, and used to set stub globals before architecture entry continues. LoadOptions are first checked for Dell-style full `EFI_LOAD_OPTION` descriptors, then measured and converted. Initrd loading tries a Linux LoadFile2 device path first, falls back to `initrd=` files from the command line, measures successful payloads into PCR/MR index 9, and installs a config table. Boot exit retrieves the memory map with slack space, lets the caller stamp architecture-specific handoff state, calls `ExitBootServices()`, and repeats with the same buffer if firmware reports `EFI_INVALID_PARAMETER`.

## Dependencies

This file depends on UEFI boot/runtime service call macros from `efistub.h`, EFI protocol definitions from `<linux/efi.h>`, architecture accessors from `<asm/efi.h>` and `<asm/setup.h>`, command-line helpers (`skip_spaces`, `next_arg`, `parse_option_str`), graphics parsing, PCI DMA disabling, memory allocation helpers, and TPM/CC protocol structures.

## Integration Points

Architecture stubs call `efi_handle_cmdline()`, `efi_load_initrd()`, `efi_exit_boot_services()`, `get_efi_config_table()`, and `efi_remap_image()` during PE entry or zboot handoff. The installed initrd and boot memory map tables are consumed by the decompressed kernel. TCG2/CC measurement integration affects firmware event logs and trusted boot validation.

## Risks

The most fragile path is `ExitBootServices()`: no allocations are allowed after the final memory map fetch, and the retry path must reuse the existing buffer. Command-line truncation preserves only a safe word boundary, so malformed quoting or long UTF-16 input can drop trailing arguments. Initrd measurement failures are warning-only, while initrd load failures are fatal after a source has been selected. Memory attribute changes are firmware-sensitive and may leave images with weaker protections if protocols fail.

## Test/Build Signals

Build coverage comes from EFI stub builds across architectures that include this helper. Runtime signals include early `efi:` log messages for parsed options, initrd source, PCR 9 measurement, memory-map exit failures, and image remap warnings. A useful boot test matrix covers `efi=nochunk`, `efi=novamap`, `noinitrd`, `video=efifb:*`, LoadFile2 initrd, command-line initrd, Secure/Measured Boot, and firmware with changing memory maps.
