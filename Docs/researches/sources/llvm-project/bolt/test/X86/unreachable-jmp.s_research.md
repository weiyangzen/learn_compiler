# Research: sources/llvm-project/bolt/test/X86/unreachable-jmp.s

## Purpose

`sources/llvm-project/bolt/test/X86/unreachable-jmp.s` checks unreachable-code elimination on an indirect-jump CFG with profile data, ensuring unreachable jump-table successors are identified and removed. It is a X86 BOLT assembly lit test with 66 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`, `JUMP_TABLE`.
- Local labels and CFG anchors: `_start`, `b`, `.lbb1`, `.lbb2`, `hotpath`, `.lexit`, `JUMP_TABLE`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data`, `--eliminate-unreachable`, `--print-cfg`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 7 RUN directive(s), 2 CHECK assertion(s), and 7 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 7 RUN directive(s) and FileCheck matches such as:
- `Successors: {{.*}} (mispreds: 0, count: 20), {{.*}} (mispreds: 0, count: 0), {{.*}} (mispreds: 0, count: 0), {{.*}} (mispreds: 0, count: 0)`
- `UCE removed 1 block` Requirements: system-linux.
