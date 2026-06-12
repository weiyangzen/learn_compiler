# Research: sources/llvm-project/bolt/test/X86/tail-duplication-pass.s

## Purpose

`sources/llvm-project/bolt/test/X86/tail-duplication-pass.s` checks moderate and aggressive tail-duplication pass behavior using focused profile data and final CFG dump assertions. It is a X86 BOLT assembly lit test with 38 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`.
- Local labels and CFG anchors: `main`, `.BB1`, `.BB2`, `.Lend`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix`, `--data`, `--print-finalized`, `--reorder-blocks=ext-tsp`, `--tail-duplication-minimum-offset=1`, `--tail-duplication=aggressive`, `--tail-duplication=moderate`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 10 RUN directive(s), 7 CHECK assertion(s), and 4 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 10 RUN directive(s) and FileCheck matches such as:
- `1 main 2 1 main #.BB2# 0 10`
- `BOLT-INFO: tail duplication modified 1 ({{.*}}%) functions; duplicated 1 blocks (1 bytes) responsible for {{.*}} dynamic executions ({{.*}}% of all block executions)`
- `BB Layout   : .LBB00, .Ltail-dup0, .Ltmp0, .Ltmp1`
- `.Ltail-dup0 (1 instructions, align : 1)` Requirements: system-linux.
