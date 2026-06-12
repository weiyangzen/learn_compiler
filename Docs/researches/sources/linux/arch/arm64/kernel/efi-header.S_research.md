# Research: sources/linux/arch/arm64/kernel/efi-header.S

## Purpose
This assembly file generates the PE/COFF header material embedded in the arm64 kernel image so the image can be recognized and loaded as a UEFI application.

## Important APIs and Data Structures
- `efi_signature_nop`: emits either the fake `"MZ"` opcode sequence or a plain `nop` depending on `CONFIG_EFI`.
- `__EFI_PE_HEADER`: macro that lays out the full PE/COFF file header, optional header, data-directory entries, debug directory, and section table.
- Internal labels such as `.L_head`, `.Loptional_header`, `.Lsection_table`, `.Lefi_debug_table`, and `.Lefi_header_end` define offsets used to fill PE fields.
- Uses constants from `linux/pe.h` and kernel image symbols like `__efistub_efi_pe_entry`, `__initdata_begin`, `_end`, and `__pecoff_data_size`.

## Control Flow
There is no runtime control flow here; the logic is assembly-time layout generation. If `CONFIG_EFI` is enabled, the macros emit a PE header with correct machine type, section counts, image sizes, entry point RVA, and section descriptors for `.text` and `.data`. Optional debug directory records are emitted when `CONFIG_DEBUG_EFI` or `CONFIG_ARM64_BTI_KERNEL` is enabled, with payloads placed in an addressable section because PE debug directory RVAs must point into section-covered ranges.

If `CONFIG_EFI` is disabled, the macros collapse to a plain NOP at the image start and a zero PE header offset, preserving bootloader probing behavior without advertising UEFI bootability.

## Dependencies
- PE/COFF constants from `linux/pe.h`.
- Layout constants such as `SEGMENT_ALIGN`, `PECOFF_FILE_ALIGNMENT`, and efistub version fields from the surrounding arm64 image build.
- Build-time config options `CONFIG_EFI`, `CONFIG_DEBUG_EFI`, and `CONFIG_ARM64_BTI_KERNEL`.

## Integration Points
- Consumed by the arm64 kernel image assembly/link flow to prepend a UEFI-compatible header.
- The generated `AddressOfEntryPoint` points at the EFI stub entry symbol, tying this file directly to EFI boot logic.
- BTI metadata emitted here informs firmware and tooling about forward-edge CFI compatibility.

## Risks
- This file encodes binary-format offsets manually. Any symbol or alignment mistake produces a boot image that may still link but fail under EFI firmware.
- The `"MZ"` signature trick depends on a specific instruction encoding; replacing it casually would break EFI image detection.
- Debug directory handling is subtle because header RVAs are invalid unless backed by a declared section.

## Test/Build Signals
- Entirely build-time; the strongest signals are successful EFI boot and tools being able to parse the kernel image as PE/COFF.
- `CONFIG_EFI` toggles whether real PE content is emitted.
- `CONFIG_DEBUG_EFI` and `CONFIG_ARM64_BTI_KERNEL` add optional debug/data-directory records, so those configs materially change the binary layout.
