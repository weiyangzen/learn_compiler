# Research: sources/llvm-project/bolt/test/X86/loop-inversion-pass.s

## Purpose

`sources/llvm-project/bolt/test/X86/loop-inversion-pass.s` validates the loop inversion optimization using hand-authored profile data, comparing block layouts with and without `--loop-inversion-opt` under different reorder strategies. It is a X86 BOLT assembly lit test with 53 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`.
- Local labels and CFG anchors: `main`, `.Jloop`, `.J1`, `.Lend`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix="CHECK2"`, `--check-prefix="CHECK3"`, `--data`, `--loop-inversion-opt`, `--print-finalized`, `--reorder-blocks=ext-tsp`, `--reorder-blocks=none`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 15 RUN directive(s), 5 CHECK assertion(s), and 4 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 15 RUN directive(s) and FileCheck matches such as:
- `llvm-bolt %t.exe --data %t.fdata3 --reorder-blocks=none \`
- `# FDATA: 1 main 2 1 main #.J1# 0 420`
- `BB Layout   : .LBB00, .Ltmp0, .Ltmp1, .LFT0`
- `BB Layout   : .LBB00, .Ltmp1, .LFT0, .Ltmp0` Requirements: system-linux.
