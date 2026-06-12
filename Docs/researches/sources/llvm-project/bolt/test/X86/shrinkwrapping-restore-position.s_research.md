# Research: sources/llvm-project/bolt/test/X86/shrinkwrapping-restore-position.s

## Purpose

`sources/llvm-project/bolt/test/X86/shrinkwrapping-restore-position.s` verifies that shrink-wrapping chooses legal restore positions in the CFG, especially around exits where the restored state must dominate returns. It is a X86 BOLT assembly lit test with 66 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`.
- Local labels and CFG anchors: `_start`, `b`, `cold_path`, `hot_path`, `end`, `rel`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix`, `--print-imm-hex`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 11 RUN directive(s), 8 CHECK assertion(s), and 6 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`, `llvm-objdump`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 11 RUN directive(s) and FileCheck matches such as:
- `.cfi_startproc`
- `BOLT-INFO: Shrink wrapping moved 2 spills inserting load/stores and 0 spills inserting push/pops`
- `<_start>:`
- `leaq    (%rbp), %rsp` Requirements: system-linux.
