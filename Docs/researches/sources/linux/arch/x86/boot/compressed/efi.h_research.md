# Research: sources/linux/arch/x86/boot/compressed/efi.h

## Purpose
This header defines the minimal EFI namespace used by the compressed x86 boot code, intentionally avoiding inclusion of the normal kernel EFI headers.

## Important APIs/Data Structures
- Type aliases and structs: `efi_guid_t`, `efi_table_hdr_t`, `efi_memory_desc_t`, `efi_config_table_64_t`, `efi_config_table_32_t`, `efi_system_table_64_t`, `efi_system_table_32_t`, and `struct efi_unaccepted_memory`.
- GUID constants: `ACPI_TABLE_GUID`, `ACPI_20_TABLE_GUID`, `EFI_CC_BLOB_GUID`, and `LINUX_EFI_UNACCEPTED_MEM_TABLE_GUID`.
- Inline helpers: `efi_guidcmp()` and `efi_soft_reserve_enabled()`.
- Macro helpers: `EFI_GUID(...)` and `efi_early_memdesc_ptr(...)`.

## Control Flow
- The header first blocks accidental inclusion alongside kernel-proper EFI namespaces.
- It then declares GUID and table-layout definitions used by the decompressor.
- The final section exposes `efi_soft_reserve_enabled()` either through a CONFIG_EFI-backed helper call or a constant-false stub.

## Dependencies
- Relies on fundamental kernel types like `guid_t`, `u32`, `u64`, `bool`, and `memcmp`.
- Some inline behavior is conditional on `CONFIG_EFI` and `CONFIG_EFI_SOFT_RESERVE`.

## Integration Points
- `efi.c`, `acpi.c`, `kaslr.c`, and `mem.c` all consume these definitions.
- The unaccepted-memory GUID and structure layout are the contract between EFI-provided setup data and `mem.c`.

## Risks
- Structure layout must match firmware ABI exactly; changes here can corrupt early EFI parsing.
- The header intentionally duplicates a subset of EFI definitions. Divergence from the broader kernel EFI ABI is a maintenance risk.
- The hard error on including kernel-proper EFI headers reflects a namespace split that must be preserved.

## Test/Build Signals
- Build signal is successful inclusion in decompressor sources without namespace conflicts.
- Runtime signals include correct parsing of EFI config tables, memory maps, and the unaccepted-memory table.
