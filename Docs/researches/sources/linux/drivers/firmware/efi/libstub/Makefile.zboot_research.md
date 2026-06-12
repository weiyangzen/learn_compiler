# Research: sources/linux/drivers/firmware/efi/libstub/Makefile.zboot

## Purpose
This included Makefile builds the generic EFI decompressor image for zboot. It pads the raw kernel payload, compresses it, wraps it as an object, builds a zboot PE/COFF-compatible ELF image, and emits a binary `.efi` image.

## Important APIs/Data Structures
Key variables supplied by the including arch Makefile are `EFI_ZBOOT_PAYLOAD`, `EFI_ZBOOT_BFD_TARGET`, `EFI_ZBOOT_MACH_TYPE`, and `EFI_ZBOOT_FORWARD_CFI`. Important targets are `vmlinux.bin`, `vmlinuz`, `vmlinuz.o`, `zboot-header.o`, `vmlinuz.efi.elf`, and `vmlinuz.efi`.

## Control Flow
`vmlinux.bin` copies and pads the payload to the uncompressed in-memory size. `vmlinuz` compresses using gzip by default or zstd when selected. Objcopy turns the compressed payload into a binary object. The zboot header is assembled with machine type and compression metadata, then the linker script combines it with the libstub archive, and objcopy emits the final EFI binary.

## Dependencies
Dependencies include arch-provided variables, compression commands/macros, `zboot-header.S`, optional SBAT file, `zboot.lds`, the libstub archive, objcopy, linker, hexdump, and truncate.

## Integration Points
Architecture boot Makefiles include this file after setting zboot parameters. The resulting `vmlinuz.efi` is the bootable EFI decompressor that carries and launches the compressed kernel payload.

## Risks
Incorrect payload size padding or compression metadata can produce images that bootloaders cannot decompress or validate. Forward-CFI metadata must match architecture policy. The Makefile intentionally avoids eager artifact references, so target variable expansion ordering matters.

## Test/Build Signals
Build signals are successful creation of `vmlinux.bin`, `vmlinuz`, `vmlinuz.o`, `vmlinuz.efi.elf`, and `vmlinuz.efi`. Runtime validation is booting the generated EFI image and confirming decompression and kernel entry work for gzip and zstd variants.
