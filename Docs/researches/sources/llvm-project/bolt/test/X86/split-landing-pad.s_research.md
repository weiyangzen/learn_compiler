# Research: sources/llvm-project/bolt/test/X86/split-landing-pad.s

## Purpose

`sources/llvm-project/bolt/test/X86/split-landing-pad.s` verifies BOLT diagnostics for split exception landing-pad fragments, expecting affected hot and cold fragments to be ignored rather than misoptimized. It is a X86 BOLT assembly lit test with 261 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `bar`, `foo`, `foo.cold.1`, `main`, `DW.ref.__gxx_personality_v0`.
- Local labels and CFG anchors: `bar`, `.LBB0_2`, `.Lfunc_end0`, `foo`, `.Lfunc_begin0`, `.Ltmp0`, `.Ltmp1`, `.LBB1_1`, and 24 more.
- Special sections/tables: `.gcc_except_table`, `.data.DW.ref.__gxx_personality_v0`, `".note.GNU-stack"`.
- Lit/BOLT options: none declared directly.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 3 RUN directive(s), 3 CHECK assertion(s), and 32 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 3 RUN directive(s) and FileCheck matches such as:
- `BOLT-WARNING: Ignoring foo`
- `BOLT-WARNING: Ignoring foo.cold.1`
- `BOLT-WARNING: skipped 2 functions due to cold fragments` Requirements: system-linux.
