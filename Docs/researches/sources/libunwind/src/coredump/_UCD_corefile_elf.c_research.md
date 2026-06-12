# Research: sources/libunwind/src/coredump/_UCD_corefile_elf.c

## Purpose
Supplies common ELF core-file helpers for reading whole `PT_NOTE` segments and iterating their contained notes.

## Important APIs/Data Structures
Exports `_UCD_elf_read_segment()` and `_UCD_elf_visit_notes()`. The second function drives a `note_visitor_t` callback over parsed note records using `Elf64_Nhdr` layout, relying on the ELF note-format identity between 32-bit and 64-bit headers.

## Control Flow
`_UCD_elf_read_segment()` seeks to a program-header offset, allocates a buffer sized to `p_filesz`, and reads the bytes into memory. `_UCD_elf_visit_notes()` walks that buffer by repeatedly computing aligned note sizes from the header, extracting name and descriptor pointers, calling the supplied visitor, and stopping on visitor error.

## Dependencies
Uses `_UCD_internal.h` for `UCD_info`, `coredump_phdr_t`, and the visitor typedef, plus libc/syscall services for file I/O and allocation.

## Integration Points
These helpers are shared by thread-note extraction and Linux `NT_FILE` parsing. They are the normalized entry point for any future coredump note decoders.

## Risks
There is little structural validation of malformed note segments beyond loop bounds and callback return codes. Corrupt note sizes could still create bad traversal behavior if the core file is hostile.

## Test/Build Signals
Compilation is straightforward. Runtime tests should cover multiple `PT_NOTE` segments, mixed note types, and malformed-note rejection behavior.
