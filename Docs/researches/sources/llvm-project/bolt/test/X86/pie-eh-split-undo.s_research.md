# Research: sources/llvm-project/bolt/test/X86/pie-eh-split-undo.s

## Purpose

`sources/llvm-project/bolt/test/X86/pie-eh-split-undo.s` checks PIE exception-handling splitting behavior where split EH processing must be undone or constrained around landing pads and LSDA state. It is a X86 BOLT assembly lit test with 86 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `foo`, `_start`.
- Local labels and CFG anchors: `foo`, `_start`, `.Lfunc_begin0`, `.Ltmp0`, `.Ltmp1`, `.LLP1`, `LLP0`, `.Lfunc_end0`, and 4 more.
- Special sections/tables: `.gcc_except_table`.
- Lit/BOLT options: `--data`, `--pie`, `--print-after-lowering`, `--print-only=_start`, `--split-all-cold`, `--split-eh`, `--split-functions`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 7 RUN directive(s), 10 CHECK assertion(s), and 12 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `ld.lld`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 7 RUN directive(s) and FileCheck matches such as:
- `Binary Function "_start"`
- `IsSplit :`
- `0`
- `{{^[^[:space:]]+}} (0 instructions` Requirements: system-linux.
