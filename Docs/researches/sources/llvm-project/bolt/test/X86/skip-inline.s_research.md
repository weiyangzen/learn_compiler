# Research: sources/llvm-project/bolt/test/X86/skip-inline.s

## Purpose

`sources/llvm-project/bolt/test/X86/skip-inline.s` checks inline debug-info skipping behavior so BOLT can avoid problematic inline scopes while still processing the binary and selected function data. It is a X86 BOLT assembly lit test with 26 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`, `main`, `foo`.
- Local labels and CFG anchors: `_start`, `main`, `foo`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix=CHECK-INLINE`, `--check-prefix=CHECK-NO-INLINE`, `--filetype=obj`, `--inline-small-functions`, `--print-finalized`, `--print-only=main`, `--skip-inline=foo`, `--triple=x86_64-unknown-unknown`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 6 RUN directive(s), 5 CHECK assertion(s), and 3 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `ld.lld`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 6 RUN directive(s) and FileCheck matches such as:
- `llvm-bolt %t.exe --inline-small-functions --skip-inline=foo --print-finalized \`
- `Binary Function "main"`
- `ud2`
- `Binary Function "main"`
