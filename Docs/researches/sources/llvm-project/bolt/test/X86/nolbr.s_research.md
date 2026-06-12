# Research: sources/llvm-project/bolt/test/X86/nolbr.s

## Purpose

`sources/llvm-project/bolt/test/X86/nolbr.s` tests non-LBR profile ingestion by generating `link_fdata --no-lbr` data and verifying that BOLT switches to basic-samples profile handling. It is a X86 BOLT assembly lit test with 39 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`.
- Local labels and CFG anchors: `_start`, `a`, `b`, `c`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix=CHECK-BOLT`, `--check-prefix=CHECK-FDATA`, `--data`, `--dyno-stats`, `--input-file`, `--no-lbr`, `--print-only=_start`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 8 RUN directive(s), 6 CHECK assertion(s), and 4 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `FileCheck`, `llvm-strip`, `clang`, `llvm-bolt`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 8 RUN directive(s) and FileCheck matches such as:
- `llvm-strip --strip-unneeded %t.o`
- `no_lbr`
- `1 _start [[#]] 1`
- `BOLT-INFO: pre-processing profile using branch profile reader` Requirements: system-linux.
