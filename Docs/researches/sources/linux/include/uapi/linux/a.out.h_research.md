# Research: sources/linux/include/uapi/linux/a.out.h

## Purpose
`a.out.h` preserves the userspace ABI for legacy a.out executable and object-file metadata. It provides machine identifiers, magic-number helpers, file offset macros, load-address calculations, symbol table records, and relocation formats.

## Important APIs/Data Structures
Important macros include `N_MAGIC`, `N_MACHTYPE`, `N_FLAGS`, `N_SET_INFO`, magic constants `OMAGIC`, `NMAGIC`, `ZMAGIC`, `QMAGIC`, and offset helpers such as `N_TXTOFF`, `N_DATOFF`, `N_SYMOFF`, and `N_STROFF`. `struct nlist` describes symbol table entries. The relocation structure describes relocation address, symbol number or section-relative status, pc-relative flag, length, external flag, and optional branch/jump behavior.

## Control Flow
Object tools read `struct exec` from the architecture-specific include, classify the file by magic, compute section offsets, then parse relocation, symbol, and string-table records using these macros. Loaders use text/data/bss address helpers to place segments.

## Dependencies
The header depends on `asm/a.out.h` for `struct exec` and architecture overrides. Userspace builds may include `unistd.h` for `getpagesize()` unless compiling inside the kernel.

## Integration Points
It integrates binfmt loaders, old toolchains, debuggers, and binary utilities with architecture-specific a.out layout definitions.

## Risks
Most risks are ABI fossil risks: macro behavior varies by architecture, `SEGMENT_SIZE` can depend on runtime page size, and pointer fields in `struct nlist` are historical. Modern code should avoid assuming ELF-like semantics.

## Test/Build Signals
Signals include successful UAPI compilation on target architectures, binutils compatibility tests for known a.out samples, and checks that offset/address macros match architecture `struct exec` layouts.
