# Research: sources/llvm-project/bolt/test/X86/shrinkwrapping-popf.s

## Purpose

`sources/llvm-project/bolt/test/X86/shrinkwrapping-popf.s` exercises shrink-wrapping of flags save/restore sequences involving `pushf`/`popf`, a case with side-effectful flag state. It is a X86 BOLT assembly lit test with 32 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`.
- Local labels and CFG anchors: `_start`, `b`, `c`, `a`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data`, `--frame-opt=all`, `--lite=0`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 5 RUN directive(s), 0 CHECK assertion(s), and 4 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline.

## Test/Build Signals

Primary signals are successful execution of 5 RUN directive(s) and FileCheck matches such as:
- No explicit `CHECK` lines; success is determined by the `RUN` pipeline completing without diagnostics. Requirements: system-linux.
