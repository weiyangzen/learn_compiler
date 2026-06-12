# Research: sources/linux/arch/riscv/kernel/efi-header.S

## Purpose
Defines the PE/COFF header emitted into the RISC-V kernel image when EFI boot support is enabled.

## Important APIs/Data Structures
- Macro-expanded `__EFI_PE_HEADER` content references `_start`, `__efistub_efi_pe_entry`, `efi_header_end`, `__pecoff_text_end`, `_end`, and section sizing constants.
- Encodes image metadata such as machine type, section table entries, alignment, subsystem, and header sizes.

## Control Flow
There is no runtime flow. The assembly emits a static binary header that boot firmware parses before transferring control to the EFI stub entry.

## Dependencies
Depends on PE definitions in `linux/pe.h`, size constants, and symbol aliases exported through `image-vars.h` and the main image layout.

## Integration Points
Included from `head.S` so the boot image contains both the Linux image header and the EFI PE/COFF header. It is tightly coupled to EFI stub symbol aliasing in `image-vars.h`.

## Risks
- Header offsets and sizes must match the final linked image exactly; otherwise EFI loaders may reject or misload the kernel.
- Symbol alias drift between stub-visible names and actual linked symbols breaks entrypoint resolution.

## Test/Build Signals
- Only active under `CONFIG_EFI`.
- Successful EFI boot is the primary runtime signal that the generated header is coherent.
