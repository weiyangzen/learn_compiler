# Research: sources/llvm-project/bolt/test/X86/rseq.s

## Purpose

`sources/llvm-project/bolt/test/X86/rseq.s` checks detection of Linux restartable-sequence references in normal and PIE binaries, covering both the main text and `__rseq_abort` section. It is a X86 BOLT assembly lit test with 38 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`.
- Local labels and CFG anchors: `_start`, `.L1`, `.L2`, `.L3`.
- Special sections/tables: `__rseq_abort`, `__rseq_cs`.
- Lit/BOLT options: `--print-cfg`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 4 RUN directive(s), 2 CHECK assertion(s), and 4 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 4 RUN directive(s) and FileCheck matches such as:
- `restartable sequence reference detected in _start`
- `restartable sequence reference detected in __rseq_abort`
