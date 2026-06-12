# Research: sources/llvm-project/bolt/test/X86/profile-quality-reporting-small-binary.s

## Purpose

`sources/llvm-project/bolt/test/X86/profile-quality-reporting-small-binary.s` verifies profile quality metric reporting on a very small binary, ensuring hot-function reporting handles small sample sets and percentage cutoffs. It is a X86 BOLT assembly lit test with 35 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `func`, `main`.
- Local labels and CFG anchors: `func`, `LLfunc_end`, `main`, `LLmain_func`, `.Lmain_end`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data=%t.fdata`, `--filetype=obj`, `--strip-unneeded`, `--triple`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 6 RUN directive(s), 2 CHECK assertion(s), and 5 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 6 RUN directive(s) and FileCheck matches such as:
- `BOLT-INFO: profile quality metrics for the hottest 2 functions (reporting top 5% values): function CFG discontinuity 0.00%; call graph flow conservation gap 0.00%; CFG flow conservation gap 0.00% (weighted) 0.00% (worst); exception handling usage 0.00% (of total BBEC) 0.00% (of total InvokeEC)`
- `BOLT-INFO:`
