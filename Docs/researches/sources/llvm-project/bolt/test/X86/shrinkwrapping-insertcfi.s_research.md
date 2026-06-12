# Research: sources/llvm-project/bolt/test/X86/shrinkwrapping-insertcfi.s

## Purpose

`sources/llvm-project/bolt/test/X86/shrinkwrapping-insertcfi.s` checks that shrink-wrapping inserts matching CFI directives when it moves callee-save pushes and pops away from the canonical entry block. It is a X86 BOLT assembly lit test with 41 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`.
- Local labels and CFG anchors: `_start`, `b`, `c`, `a`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data`, `--frame-opt=all`, `--lite=0`, `--print-fop`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 6 RUN directive(s), 6 CHECK assertion(s), and 4 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 6 RUN directive(s) and FileCheck matches such as:
- `BOLT-INFO: Shrink wrapping moved 0 spills inserting load/stores and 1 spills inserting push/pops`
- `Binary Function "_start" after frame-optimizer`
- `.LBB00 (2 instructions, align : 1)`
- `Entry Point` Requirements: system-linux.
