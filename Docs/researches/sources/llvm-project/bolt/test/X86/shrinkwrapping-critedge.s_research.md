# Research: sources/llvm-project/bolt/test/X86/shrinkwrapping-critedge.s

## Purpose

`sources/llvm-project/bolt/test/X86/shrinkwrapping-critedge.s` exercises shrink-wrapping over a critical-edge-like CFG so save/restore placement remains valid across shared successors and branch edges. It is a X86 BOLT assembly lit test with 35 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`.
- Local labels and CFG anchors: `_start`, `c`, `b`, `d`, `f`, `JT`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data`, `--eliminate-unreachable=false`, `--frame-opt=all`, `--relocs`, `--simplify-conditional-tail-calls=false`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 8 RUN directive(s), 0 CHECK assertion(s), and 6 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline.

## Test/Build Signals

Primary signals are successful execution of 8 RUN directive(s) and FileCheck matches such as:
- No explicit `CHECK` lines; success is determined by the `RUN` pipeline completing without diagnostics. Requirements: system-linux.
