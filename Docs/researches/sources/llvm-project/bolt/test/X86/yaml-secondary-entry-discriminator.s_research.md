# Research: sources/llvm-project/bolt/test/X86/yaml-secondary-entry-discriminator.s

## Purpose

`sources/llvm-project/bolt/test/X86/yaml-secondary-entry-discriminator.s` tests YAML profile emission and consumption for functions with secondary entry points and discriminator-sensitive branch/call records. It is a X86 BOLT assembly lit test with 145 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `func`, `secondary_entry`, `main`, `Lcall`, `Lindcall`.
- Local labels and CFG anchors: `func`, `secondary_entry`, `main`, `Lcall`, `Lindcall`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix`, `--check-prefix=CHECK-CFG`, `--data`, `--enable-bat`, `--funcs=func`, `--funcs=main,func`, `--input-file`, `--pa`, and 6 more.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 25 RUN directive(s), 31 CHECK assertion(s), and 5 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`, `perf2bolt`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 25 RUN directive(s) and FileCheck matches such as:
- `FileCheck %s -input-file %t.yaml`
- `- name:    main`
- `fid:     2`
- `hash:    {{.*}}` Requirements: system-linux.
