# Research: sources/linux/tools/testing/selftests/x86/clang_helpers_64.S

## Purpose
This assembly helper provides 64-bit routines needed by x86 selftests when compiler inline assembly is insufficient, including segment-relative dereference and a page-aligned syscall test site.

## Important APIs/Data Structures
It exports `dereference_seg_base`, `test_page`, and `test_syscall_insn`. `test_page` is page-aligned and filled so that `test_syscall_insn` lands at the end of one page.

## Control Flow
`dereference_seg_base` reads `mov %gs:(0), %rax` and returns. The `test_page` section pads with `0xcc` bytes up to a `syscall` instruction, with an assembler assertion that the page is exactly one page long.

## Dependencies
It depends on x86_64 assembly, linker section placement, and callers that set `%gs` or inspect the exported syscall instruction.

## Integration Points
The x86 Makefile attaches it to `fsgsbase_restore_64` and `sysret_rip_64`. It complements the 32-bit helper file.

## Risks
The exact page layout is part of the test contract; changing alignment or padding can invalidate callers that rely on boundary placement.

## Test/Build Signals
Assembler errors catch page-size layout regressions. Runtime checks are performed by the C tests using the exported symbols.
