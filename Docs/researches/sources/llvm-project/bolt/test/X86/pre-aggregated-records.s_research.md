# Research: sources/llvm-project/bolt/test/X86/pre-aggregated-records.s

## Purpose

`sources/llvm-project/bolt/test/X86/pre-aggregated-records.s` tests parsing of pre-aggregated branch-stack profile records, including successful aggregate reads and diagnostics for malformed record type or hexadecimal fields. It is a X86 BOLT assembly lit test with 60 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`.
- Local labels and CFG anchors: `main`, `Lbr`, `Ltrue`, `Lfalse`, `Lret`, `Lretins`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix=CHECK-BAD-HEX`, `--check-prefix=CHECK-BAD-TYPE`, `--check-prefix=CHECK-PARSE`, `--pa`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 11 RUN directive(s), 3 CHECK assertion(s), and 6 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `ld.lld`, `link_fdata`, `perf2bolt`, `FileCheck`, `not`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 11 RUN directive(s) and FileCheck matches such as:
- `read 6 aggregated brstack entries`
- `expected T, R, S, E, B, F, f or r`
- `expected hexadecimal number` Requirements: system-linux.
