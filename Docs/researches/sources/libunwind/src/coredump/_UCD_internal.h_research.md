# Research: sources/libunwind/src/coredump/_UCD_internal.h

## Purpose
Central internal header for the coredump backend. It defines the core state structures, target-adapted thread-status type aliases, and internal helper prototypes shared across `_UCD_*` translation units.

## Important APIs/Data Structures
Key structures are `coredump_phdr_t`, `struct UCD_thread_info`, and `struct UCD_info`. `UCD_info` owns the core-file descriptor, normalized program headers, backing-file table, active thread pointers, thread array, and `struct elf_dyn_info edi` cache. The header also defines `note_visitor_t` and prototypes for note parsing and ELF-image helpers.

## Control Flow
There is no runtime logic here, but it shapes the coredump subsystem’s lifecycle: `_UCD_create()` populates these structures, accessors read from them, and `_UCD_destroy()` frees them.

## Dependencies
Pulls in config-derived procfs and ptrace headers, `libunwind-coredump.h`, `libunwind_i.h`, and `ucd_file_table.h`.

## Integration Points
This is the private contract between coredump parsing, DWARF lookup, and backing-file management. Any change to `UCD_info` affects nearly every coredump source file.

## Risks
It mixes platform-conditional type aliases and ownership-bearing fields in one struct, so portability and lifetime assumptions are concentrated here. The `uoff_t` definition is also tied to `off_t` width assumptions.

## Test/Build Signals
Compiler errors on unsupported proc-status layouts are intentional guardrails. ABI-sensitive testing should confirm that architecture-specific `UCD_proc_status_t` selection matches the target core-note format.
