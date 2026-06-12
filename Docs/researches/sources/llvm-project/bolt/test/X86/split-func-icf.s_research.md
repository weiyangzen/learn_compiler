# Research: sources/llvm-project/bolt/test/X86/split-func-icf.s

## Purpose

`sources/llvm-project/bolt/test/X86/split-func-icf.s` exercises split-fragment registration when identical-code-folding-like cold fragments can be associated with more than one parent candidate. It is a X86 BOLT assembly lit test with 102 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`, `main2`, `main2.cold.1`, `main.cold.1`, `JUMP_TABLE1`, `JUMP_TABLE2`.
- Local labels and CFG anchors: `main`, `LBB0`, `LBB1`, `LBB2`, `LBB3`, `main2`, `LBB20`, `LBB21`, and 7 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--print-disasm`, `--print-only=main2.cold.1`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 4 RUN directive(s), 9 CHECK assertion(s), and 15 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 4 RUN directive(s) and FileCheck matches such as:
- `unclaimed PC-relative relocations left in data`
- `BOLT-INFO: marking main2.cold.1(*2) as a fragment of main2`
- `BOLT-INFO: marking main2.cold.1(*2) as a fragment of main`
- `Binary Function "main2.cold.1(*2)" after disassembly` Requirements: system-linux.
