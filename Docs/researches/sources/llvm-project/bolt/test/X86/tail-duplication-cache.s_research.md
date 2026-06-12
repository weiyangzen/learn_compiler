# Research: sources/llvm-project/bolt/test/X86/tail-duplication-cache.s

## Purpose

`sources/llvm-project/bolt/test/X86/tail-duplication-cache.s` checks the cache-oriented tail-duplication mode, comparing duplicated-block statistics and final block layout against a no-duplication threshold case. It is a X86 BOLT assembly lit test with 60 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`.
- Local labels and CFG anchors: `main`, `.BB0`, `.BB0_br`, `.BB1`, `.BB1_br`, `.BB2`, `.BB3`, `.BB3_br`, and 2 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix="CHECK2"`, `--data`, `--print-finalized`, `--reorder-blocks=none`, `--tail-duplication=cache`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 10 RUN directive(s), 5 CHECK assertion(s), and 10 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 10 RUN directive(s) and FileCheck matches such as:
- `1 main #.BB0_br# 1 main #.BB4# 0 100`
- `BOLT-INFO: tail duplication modified 1 ({{.*}}%) functions; duplicated 1 blocks (13 bytes) responsible for 50 dynamic executions ({{.*}}% of all block executions)`
- `BB Layout   : .LBB00, .Ltmp0, .Ltmp1, .Ltmp2, .Ltmp3, .Ltmp4, .Ltmp5, .Ltail-dup0, .Ltmp6`
- `BOLT-INFO: tail duplication modified 0 (0.00%) functions; duplicated 0 blocks (0 bytes) responsible for 0 dynamic executions (0.00% of all block executions)` Requirements: system-linux.
