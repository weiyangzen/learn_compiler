# Research: sources/linux/arch/arm/boot/compressed/efi-header.S

## Purpose
This file defines assembler macros that prepend an ARM PE/COFF-compatible EFI header to the decompressor image when `CONFIG_EFI_STUB` is enabled, while remaining safe to execute under the normal ARM Linux boot protocol.

## Important APIs/data structures
- `__initial_nops` emits either ordinary NOPs or the two-instruction `MZ`-compatible sequence needed for EFI image recognition.
- `__EFI_HEADER` emits the DOS header field, PE signature, COFF header, optional header, and section table definitions.
- Important computed symbols include `__efi_start`, `__pecoff_code_size`, `__pecoff_data_size`, `__pecoff_end`, and `efi_pe_entry`.

## Control flow
- This file does not define a standalone function; instead it provides macros that other startup assembly includes expand into the final image layout.
- When EFI is disabled, the macros collapse to plain startup NOP behavior.

## Dependencies
- Uses PE definitions from `<linux/pe.h>` and size constants from `<linux/sizes.h>`.
- Depends on startup assembly defining labels such as `start`, `efi_pe_entry`, and section-boundary symbols.

## Integration points
- Bridges the ARM zImage/decompressor binary format with UEFI firmware expectations by giving the image a valid PE/COFF view.

## Risks
- Layout-sensitive header generation is brittle: wrong offsets, section sizes, or entry calculations would break either EFI loading or standard ARM boot execution.
- The dual-use startup bytes are a deliberate compatibility trick and therefore easy to misunderstand during modification.

## Test/build signals
- Build-time success comes from correct macro expansion into the final startup object.
- Runtime validation is successful loading both via the ARM boot protocol and via EFI stub firmware paths.
