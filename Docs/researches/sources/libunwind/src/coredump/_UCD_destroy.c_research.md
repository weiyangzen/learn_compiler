# Research: sources/libunwind/src/coredump/_UCD_destroy.c

## Purpose
Owns destruction of a `UCD_info` instance and all resources accumulated during coredump parsing.

## Important APIs/Data Structures
Exports `_UCD_destroy(struct UCD_info *ui)`. It releases the core-file descriptor, filename string, unwind-table cache state in `ui->edi`, backing-file table contents, program-header arrays, note/thread buffers, and finally the `UCD_info` itself.

## Control Flow
The function is null-safe. For a valid object it conditionally closes the fd, frees the filename, invalidates the dynamic unwind info cache with `invalidate_edi()`, disposes the file table, frees owned arrays, and frees the root struct.

## Dependencies
Depends on `_UCD_internal.h` for the object layout and on helpers such as `invalidate_edi()` and `ucd_file_table_dispose()`.

## Integration Points
Called on `_UCD_create()` failure paths and by any consumer finishing with a coredump context. It is the single ownership sink for the coredump subsystem.

## Risks
Correctness depends on all allocated fields being tracked in `UCD_info`. The comment in `_UCD_find_proc_info.c` about `invalidate_edi()` unmapping memory it does not own suggests subtle ownership edges around ELF image mappings.

## Test/Build Signals
Build validation is trivial. Runtime signals should include leak-free create/destroy cycles, partial-construction cleanup, and repeated disposal of contexts that opened backing files.
