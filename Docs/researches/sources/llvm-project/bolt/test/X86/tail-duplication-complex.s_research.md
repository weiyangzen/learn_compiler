# Research: sources/llvm-project/bolt/test/X86/tail-duplication-complex.s

## Purpose

`sources/llvm-project/bolt/test/X86/tail-duplication-complex.s` validates tail duplication on a multi-branch CFG with profile data and a low offset threshold, checking pass statistics and the inserted duplicate block. It is a X86 BOLT assembly lit test with 60 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`.
- Local labels and CFG anchors: `main`, `.BB0`, `.BB1`, `.BB2`, `.Lend`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data`, `--print-finalized`, `--tail-duplication-minimum-offset=1`, `--tail-duplication=moderate`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 7 RUN directive(s), 2 CHECK assertion(s), and 5 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 7 RUN directive(s) and FileCheck matches such as:
- `tail duplication modified 1 ({{.*}}%) functions; duplicated 1 blocks ({{.*}} bytes) responsible for {{.*}} dynamic executions ({{.*}} of all block executions)`
- `BB Layout   : .LBB00, .Ltmp0, .Ltail-dup0, .Ltmp1, .Ltmp2` Requirements: system-linux.
