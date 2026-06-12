# Research: sources/llvm-project/bolt/test/X86/tail-duplication-prop-bug.s

## Purpose

`sources/llvm-project/bolt/test/X86/tail-duplication-prop-bug.s` regression-tests aggressive tail duplication with constant-copy propagation enabled on jump-table control flow that previously exposed propagation bugs. It is a X86 BOLT assembly lit test with 44 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `a`.
- Local labels and CFG anchors: `a`, `b`, `e`, `f`, `d`, `h`, `i`, `g`, and 2 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data`, `--relocs`, `--strip-unneeded`, `--tail-duplication-const-copy-propagation=1`, `--tail-duplication=aggressive`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 7 RUN directive(s), 0 CHECK assertion(s), and 10 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `ld.lld`, `llvm-bolt`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline.

## Test/Build Signals

Primary signals are successful execution of 7 RUN directive(s) and FileCheck matches such as:
- No explicit `CHECK` lines; success is determined by the `RUN` pipeline completing without diagnostics. Requirements: system-linux.
