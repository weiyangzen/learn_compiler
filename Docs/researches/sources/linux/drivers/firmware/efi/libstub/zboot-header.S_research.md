# Research: sources/linux/drivers/firmware/efi/libstub/zboot-header.S

## Purpose

This assembly file emits the EFI zboot image header, DOS/PE metadata, section table, optional SBAT/debug records, and payload metadata needed for firmware to load the compressed kernel as an EFI application.

## Important APIs/Data Structures

- `__efistub_efi_zboot_header` begins with DOS magic, `zimg` type, compressed payload offset/size, compression type `COMP_TYPE`, Linux PE magic, and PE header offset.
- The PE optional header points `AddressOfEntryPoint` at `__efistub_efi_zboot_entry`.
- Section records describe `.text`, optional `.sbat`, and `.data`.
- Optional debug directory entries cover extended DLL characteristics and CodeView path.
- Macros such as `MACHINE_TYPE`, `ZBOOT_SIZE_LEN`, `COMP_TYPE`, and `ZBOOT_EFI_PATH` are supplied by the build.

## Control Flow

At assembly time, the file lays out a PE/COFF-compatible image header in `.head`, calculates offsets relative to the DOS header, emits optional sections depending on config, includes SBAT data when enabled, and aligns the end of the EFI header to 4 KiB before the rest of the image.

## Dependencies

It depends on PE constants from `<linux/pe.h>`, linker symbols for text/data/SBAT/payload ranges, and build-system-provided machine and compression macros.

## Integration Points

Firmware consumes this header to recognize and start the zboot EFI application. `zboot.c` provides the referenced entry point, and decompressor files consume the payload symbols described by the header. SBAT integration matters for Secure Boot revocation metadata.

## Risks

PE offset/size mistakes can make firmware reject the image or jump to the wrong entry. Section flags must match firmware loader expectations. SBAT/debug conditional layout changes can shift offsets, so all relative calculations must stay correct.

## Test/Build Signals

Build signals include successful assembly/link of zboot EFI images for 32-bit and 64-bit targets. Runtime validation is firmware loading the zboot image, Secure Boot acceptance when SBAT is configured, and decompressor finding the payload at the advertised offsets.
