# Research: sources/llvm-project/bolt/test/X86/register-fragments-bolt-symbols.s

## Purpose

`sources/llvm-project/bolt/test/X86/register-fragments-bolt-symbols.s` tests registration of warm/cold function fragments represented through BOLT symbol names, including profile, YAML, BAT, and pre-aggregated profile round trips. It is a X86 BOLT assembly lit test with 68 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: none declared directly.
- Local labels and CFG anchors: `chain`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--bolt-seed=7`, `--call-scale=2`, `--check-prefix=CHECK-BOLT-WARM`, `--check-prefix=CHECK-FDATA`, `--check-prefix=CHECK-FDATA-WARM`, `--check-prefix=CHECK-REGISTER`, `--check-prefix=CHECK-SYMS`, `--check-prefix=CHECK-YAML`, and 16 more.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 26 RUN directive(s), 23 CHECK assertion(s), and 1 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`, `perf2bolt`, `FileCheck`, `llvm-objcopy`, and 1 more.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 26 RUN directive(s) and FileCheck matches such as:
- `FileCheck %s --input-file %t.warm.fdata --check-prefix=CHECK-FDATA-WARM`
- `marking chain.warm/1(*2) as a fragment of chain`
- `chain`
- `chain`
