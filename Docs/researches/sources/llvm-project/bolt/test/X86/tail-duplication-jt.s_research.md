# Research: sources/llvm-project/bolt/test/X86/tail-duplication-jt.s

## Purpose

`sources/llvm-project/bolt/test/X86/tail-duplication-jt.s` exercises aggressive tail duplication on a function with jump-table control flow, ensuring jump-table metadata survives duplicated paths. It is a X86 BOLT assembly lit test with 78 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`, `a`.
- Local labels and CFG anchors: `main`, `a`, `b`, `c`, `d`, `f`, `e`, `g`, and 16 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data`, `--print-cfg`, `--relocs`, `--strip-unneeded`, `--tail-duplication=aggressive`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 8 RUN directive(s), 1 CHECK assertion(s), and 24 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 8 RUN directive(s) and FileCheck matches such as:
- `Jump table {{.*}} for function a at {{.*}} with a total count of 3` Requirements: system-linux.
