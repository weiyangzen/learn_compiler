# Research: sources/linux/tools/testing/selftests/powerpc/mm/subpage_prot.c

## Purpose
Tests PowerPC subpage protection syscall behavior for anonymous and file-backed mappings.

## Important APIs/Data Structures
Defines handlers and helpers `segv()`, `do_read()`, `do_write()`, `check_faulted()`, `run_test()`, `syscall_available()`, `test_anon()`, `test_file()`, and `main()`.

## Control Flow
The test installs a fault handler, maps memory, applies subpage protections through the relevant syscall, attempts reads and writes to protected/unprotected subpages, records faults, and repeats for anonymous and file mappings.

## Dependencies
Uses mmap, ptrace/syscall, ucontext, signal, file APIs, and `utils.h`.

## Integration Points
Covers a PowerPC-specific mm syscall and uses the mm Makefile-generated `tempfile` for file-backed cases.

## Risks
The syscall may be absent or disabled, so availability probing is important. Signal recovery and subpage index calculations must match page size and kernel ABI exactly.

## Test/Build Signals
Runtime pass means protected subpages faulted and allowed subpages remained accessible for both anonymous and file-backed mappings.
