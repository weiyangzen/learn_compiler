# Research: sources/linux/include/linux/buildid.h

## Purpose
Declares helpers for parsing ELF build IDs from memory mappings, files, raw buffers, and for initializing the kernel build ID used by stack traces or vmcore metadata.

## Important APIs/Data Structures
`BUILD_ID_SIZE_MAX` caps IDs at 20 bytes. APIs include `build_id_parse()`, `build_id_parse_file()`, `build_id_parse_nofault()`, `build_id_parse_buf()`, and `init_vmlinux_build_id()`. `struct freader` abstracts reading from a file/folio or memory buffer.

## Control Flow
Parsing functions are external. `freader_*` helpers initialize a reader, fetch ranges, and clean up mapped state. `init_vmlinux_build_id()` is real only when stacktrace build IDs or vmcore info are enabled.

## Dependencies
Includes `linux/types.h` and forward declares VMA and file types.

## Integration Points
Used by stack unwinding, perf/debug tooling support, vmcore info, and ELF note parsers.

## Risks
No-fault parsing must avoid unsafe memory access. File-backed readers must clean up folio mappings. Callers must pass buffers large enough for `BUILD_ID_SIZE_MAX`.

## Test/Build Signals
Build signals depend on `CONFIG_STACKTRACE_BUILD_ID` and `CONFIG_VMCORE_INFO`. Tests should parse valid and malformed ELF notes from buffers, VMAs, and files.
