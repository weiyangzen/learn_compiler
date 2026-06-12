# Research: sources/llvm-project/bolt/test/X86/unclaimed-pc-rel.s

## Purpose

`sources/llvm-project/bolt/test/X86/unclaimed-pc-rel.s` tests strict-mode failure when data contains an unclaimed PC-relative relocation against code. It is a X86 BOLT assembly lit test with 24 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`.
- Local labels and CFG anchors: `_start`, `.L0`.
- Special sections/tables: `.rodata`.
- Lit/BOLT options: `--strict`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 2 RUN directive(s), 1 CHECK assertion(s), and 2 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `clang`, `not`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 2 RUN directive(s) and FileCheck matches such as:
- `BOLT-ERROR: 1 unclaimed PC-relative relocation(s) left in data` Requirements: system-linux.
