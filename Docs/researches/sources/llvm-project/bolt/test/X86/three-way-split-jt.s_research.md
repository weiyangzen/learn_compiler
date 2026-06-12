# Research: sources/llvm-project/bolt/test/X86/three-way-split-jt.s

## Purpose

`sources/llvm-project/bolt/test/X86/three-way-split-jt.s` tests hot, warm, and cold split-fragment discovery around a shared jump table, including sibling processing and warnings for ignored cold fragments. It is a X86 BOLT assembly lit test with 95 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`, `main.warm`, `main.cold`, `JUMP_TABLE`.
- Local labels and CFG anchors: `main`, `LBB0`, `LBB1`, `LBB2`, `LBB3`, `main.warm`, `LBB20`, `LBB21`, and 5 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 4 RUN directive(s), 13 CHECK assertion(s), and 13 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 4 RUN directive(s) and FileCheck matches such as:
- `BOLT-INFO: marking main.warm as a fragment of main`
- `BOLT-INFO: marking main.cold as a fragment of main`
- `BOLT-INFO: processing main.warm as a sibling of non-ignored function`
- `BOLT-INFO: processing main.cold as a sibling of non-ignored function` Requirements: system-linux.
