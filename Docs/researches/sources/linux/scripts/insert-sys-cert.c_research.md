# Research: sources/linux/scripts/insert-sys-cert.c

## Purpose
This host utility inserts a certificate file into reserved certificate storage symbols inside a writable `vmlinux` ELF image and updates the kernel certificate list size accounting.

## Important APIs/Data Structures
Key symbols are `system_extra_cert`, `system_extra_cert_used`, and `system_certificate_list_size`. `struct sym` stores name, address, file offset, content pointer, and size. Helpers map ELF virtual addresses to file offsets, find symbols through either ELF symbol table or `System.map`, map/read files, and print symbol diagnostics.

## Control Flow
`main()` parses `-b vmlinux`, `-c certfile`, and optional `-s System.map`, reads the cert, mmaps `vmlinux`, validates ELF magic/class/endian/section headers, locates the three symbols, checks reserved capacity, skips if the same cert is already present, writes cert bytes and zero-fills the reserved tail, updates list size and used count, and exits.

## Dependencies
It depends on libc, POSIX file APIs, `mmap`, `<elf.h>`, host endianness matching the target ELF, and either an ELF symbol table or a matching System.map.

## Integration Points
Used by certificate build/signing flows that reserve `CONFIG_SYSTEM_EXTRA_CERTIFICATE_SIZE` space and later patch the final image.

## Risks
It modifies `vmlinux` in place. Host/target ELF class or endian mismatch is rejected. System.map fallback infers cert symbol size from the used symbol address. Bounds checks cover capacity but rely on correct symbol lookup.

## Test/Build Signals
Signals include `INFO: Symbol table found`, printed symbol addresses/offsets, successful insertion messages, warnings for already inserted or replaced certs, and errors for invalid ELF, missing symbols, or oversized certs.
