# Research: sources/linux/tools/testing/selftests/arm64/mte/check_child_memory.c

## Purpose
Tests MTE tag inheritance and fault behavior across `fork()` for anonymous and file-backed mappings with private/shared modes.

## Important APIs/Data Structures
Defines `BUFFER_SIZE`, `RUNS`, `UNDERFLOW`, `OVERFLOW`, runtime `page_size`, and `sizes[]`. Core helpers are `check_child_tag_inheritance()`, `check_child_memory_mapping()`, and `check_child_file_mapping()`. Uses `MT_FETCH_TAG`, `mte_get_tag_address()`, `mte_insert_tags()`, and common allocation helpers.

## Control Flow
`main()` computes page-size cases, runs default MTE setup, registers SIGSEGV and SIGBUS handlers, sets a 12-test plan, and evaluates anonymous/file-backed combinations. Parent allocates tagged memory with guard ranges and forks. The child writes within bounds, checks tags match the parent, then intentionally underflows and overflows and expects faults in the configured mode. The parent waits and maps child exit status to pass/fail.

## Dependencies
Depends on MTE common utilities, kselftest, signal delivery, `fork()`/`wait()`, and temporary file creation from the helper library.

## Integration Points
Complements buffer-fill tests by adding process inheritance and file mapping coverage.

## Risks
Several "file memory" evaluate calls invoke `check_child_memory_mapping()` rather than `check_child_file_mapping()`, which may be intentional reuse or a copy/paste issue worth reviewing before modifying behavior. Fault expectations depend on common signal-handler state being reset correctly for each child operation.

## Test/Build Signals
Reports 12 kselftest cases and returns `KSFT_PASS` only with zero failures.
