# Research: sources/libunwind/src/coredump/_UCD_get_threadinfo_prstatus.c

## Purpose
Parses thread-state notes from a core file for targets that expose `NT_PRSTATUS` and optionally `NT_FPREGSET`.

## Important APIs/Data Structures
Exports `_UCD_get_threadinfo()`. Internal visitors `_count_thread_notes()` and `_save_thread_notes()` walk note payloads and fill `struct UCD_thread_info` entries inside `ui->threads`.

## Control Flow
The function scans each `PT_NOTE` segment, reads it into memory, counts `NT_PRSTATUS` notes to size the thread array, `realloc`s `ui->threads`, then performs a second pass to copy `prstatus` records and paired floating-point state. `ui->n_threads` is incremented as notes are stored.

## Dependencies
Uses `_UCD_internal.h`, ELF note constants, and the shared segment/note parsing helpers from `_UCD_corefile_elf.c`.

## Integration Points
Called by `_UCD_create()` before thread selection. The resulting thread array drives `_UCD_select_thread()`, register accessors, PID retrieval, and current-signal lookup.

## Risks
The implementation assumes `NT_FPREGSET` immediately follows the relevant `NT_PRSTATUS` so it can write into `threads[n_threads-1]`. Reallocation failure handling is present, but note-order assumptions remain fragile.

## Test/Build Signals
Important runtime signals are correct thread counts for single- and multi-thread core files, valid `prstatus` copies, and correct FP-register capture when `HAVE_ELF_FPREGSET_T` is enabled.
