# Research: sources/llvm-project/bolt/test/X86/nobits-symbol.s

## Purpose

`sources/llvm-project/bolt/test/X86/nobits-symbol.s` guards BOLT handling of symbols located in a NOBITS section so those symbols do not confuse function discovery or rewriting of executable code. It is a X86 BOLT assembly lit test with 24 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `symbol_in_nobits`, `main`.
- Local labels and CFG anchors: `symbol_in_nobits`, `main`, `.LBB06`.
- Special sections/tables: `.my.nobits.section`.
- Lit/BOLT options: none declared directly.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 3 RUN directive(s), 0 CHECK assertion(s), and 3 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: section/table layout changes can alter parser counts or relocation ownership.

## Test/Build Signals

Primary signals are successful execution of 3 RUN directive(s) and FileCheck matches such as:
- No explicit `CHECK` lines; success is determined by the `RUN` pipeline completing without diagnostics.
