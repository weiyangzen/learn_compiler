# Research: sources/llvm-project/bolt/test/X86/section-end-sym.s

## Purpose

`sources/llvm-project/bolt/test/X86/section-end-sym.s` ensures BOLT rejects a symbol located exactly at the end of a section as a real function start while still reporting the decision in debug output. It is a X86 BOLT assembly lit test with 29 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`, `etext`.
- Local labels and CFG anchors: `_start`, `etext`, `.Lfoo`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--debug-only=bolt`, `--print-cfg`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 4 RUN directive(s), 3 CHECK assertion(s), and 3 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `ld.lld`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 4 RUN directive(s) and FileCheck matches such as:
- `considering symbol etext for function`
- `rejecting as symbol points to end of its section`
- `Binary Function "etext{{.*}}" after building cfg` Requirements: x86_64-linux, asserts.
