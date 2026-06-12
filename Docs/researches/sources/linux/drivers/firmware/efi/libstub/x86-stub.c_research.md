# Research: sources/linux/drivers/firmware/efi/libstub/x86-stub.c

## Purpose

This file is the full x86 EFI stub entry and handoff implementation. It creates or consumes `boot_params`, decompresses and randomizes the kernel, loads initrd, captures EFI/graphics/PCI/SMBIOS state, handles x86 quirks and confidential-computing setup, exits boot services, builds E820 memory maps, and jumps to the decompressed kernel.

## Important APIs/Data Structures

- Entry points include `efi_pe_entry()`, `efi_stub_entry()`, optional `efi_handover_entry()`, and 32/64-bit aliases.
- Global firmware pointers include `efi_system_table`, `efi_dxe_table`, loaded `image`, and memory-attribute protocol `memattr`.
- Setup-data helpers preserve PCI option ROMs, Apple properties, and extended E820 entries.
- `efi_adjust_memory_range_protection()` uses Memory Attribute Protocol or DXE services to make trampoline/kernel ranges executable/writable as needed.
- `efi_allocate_bootparams()`, `exit_boot()`, `setup_e820()`, and `efi_decompress_kernel()` are the main boot ABI builders.
- Quirk paths cover Apple firmware, AMI physical KASLR disabling, SEV-SNP unsupported features, unaccepted memory, and early PCI DMA.

## Control Flow

`efi_stub_entry()` validates the system table, obtains or allocates boot parameters, rejects unsupported SNP features, locates DXE/memory-attribute protocols, prepares 5-level paging, parses built-in and loader command lines, sets memory-encryption flags, decompresses the kernel into a randomized allocation, loads initrd, records Secure Boot mode, installs random/TPM/display/PCI/quirk/unaccepted-memory state, exits boot services, builds E820 from the final EFI map, enables SEV, toggles 5-level paging if required, and jumps with `boot_params` in RSI/ESI. Failure paths exit back to firmware.

## Dependencies

It depends on x86 boot ABI headers, EFI protocols, decompressor globals/functions, KASLR helpers, SEV/SNP helpers, E820 definitions, graphics/file/random/TPM/secureboot/memory helpers, SMBIOS support, Apple protocols, and optional DXE memory services.

## Integration Points

This is the central x86 bridge between UEFI firmware and the Linux boot protocol. It integrates with bootloaders through PE entry or handover protocol, with the decompressor through `decompress_kernel()`, with the kernel through `boot_params`, E820, setup_data chains, secure-boot fields, initrd fields, and EFI info fields, and with firmware through runtime system table and memory map handoff.

## Risks

The blast radius is large: memory-map changes around `ExitBootServices()`, setup_data chain corruption, E820 overflow, KASLR placement, decompression failures, 5-level paging toggles, SEV/SNP state, and firmware memory attributes can all prevent boot. Many firmware quirks are intentionally narrow; broad changes risk regressions on Macs, old AMI firmware, mixed-mode EFI, or confidential-computing guests.

## Test/Build Signals

Build signals include x86 EFI PE, handover, mixed-mode, KASLR, SEV, and unaccepted-memory configurations. Runtime tests should cover PE and handover boot, initrd override paths, Secure Boot, graphics handoff, PCI ROM preservation, E820 extension, `mem=`/`memmap=` KASLR disabling, `no5lvl`, SEV-SNP guests, and firmware with/without Memory Attribute Protocol.
