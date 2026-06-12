# Research: sources/llvm-project/bolt/test/X86/zero-density.s

## Purpose

`sources/llvm-project/bolt/test/X86/zero-density.s` checks perf2bolt profile-density filtering when sampled functions have effectively zero density, ensuring warnings and empty-profile behavior are reported. It is a X86 BOLT assembly lit test with 32 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `trampoline`, `main`.
- Local labels and CFG anchors: `trampoline`, `main`, `Ljmp`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--pa`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 5 RUN directive(s), 2 CHECK assertion(s), and 3 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `ld.lld`, `link_fdata`, `llvm-strip`, `perf2bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 5 RUN directive(s) and FileCheck matches such as:
- `Functions with density >= {{.*}} account for 99.00% total sample counts.`
- `the output profile is empty or the --profile-density-cutoff-hot option is set too low.`
