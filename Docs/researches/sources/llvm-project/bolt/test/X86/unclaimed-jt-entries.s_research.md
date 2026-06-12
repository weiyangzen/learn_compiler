# Research: sources/llvm-project/bolt/test/X86/unclaimed-jt-entries.s

## Purpose

`sources/llvm-project/bolt/test/X86/unclaimed-jt-entries.s` exercises perf2bolt and BOLT behavior when jump-table entries remain unclaimed, checking profile conversion and residual relocation warnings. It is a X86 BOLT assembly lit test with 75 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`, `L4`.
- Local labels and CFG anchors: `main`, `L5`, `L5_ret`, `.L9`, `.L8`, `.L3`, `.L6`, `.Lend`, and 1 more.
- Special sections/tables: `.rodata`.
- Lit/BOLT options: `--check-prefix=CHECK-FDATA`, `--check-prefix=CHECK-P2B`, `--input-file`, `--pa`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 8 RUN directive(s), 5 CHECK assertion(s), and 9 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `link_fdata`, `llvm-strip`, `perf2bolt`, `FileCheck`, `llvm-bolt`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 8 RUN directive(s) and FileCheck matches such as:
- `PERF2BOLT: traces mismatching disassembled function contents: 0`
- `Binary Function "main"`
- `IsSimple : 0`
- `1 main 0 1 main 7 0 1` Requirements: system-linux.
