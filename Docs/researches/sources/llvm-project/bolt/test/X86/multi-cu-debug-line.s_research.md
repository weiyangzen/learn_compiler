# Research: sources/llvm-project/bolt/test/X86/multi-cu-debug-line.s

## Purpose

`sources/llvm-project/bolt/test/X86/multi-cu-debug-line.s` builds a split-file multi-compilation-unit debug-line fixture to check BOLT debug-line preservation, normalization, duplicate suppression, and handling of empty function selections. It is a X86 BOLT assembly lit test with 327 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`, `helper_function`.
- Local labels and CFG anchors: `main`, `.Lfunc_begin0`, `.Lfunc_end0`, `common_inline_function`, `.Lfunc_begin1`, `.Lfunc_end1`, `.Lcu_begin0`, `.Ldebug_info_start0`, and 8 more.
- Special sections/tables: `.debug_abbrev`, `.debug_info`, `.debug_str`, `.debug_line`.
- Lit/BOLT options: `--allow-empty`, `--check-prefix=BASIC`, `--check-prefix=MULTI-CU`, `--check-prefix=NO-DUPLICATES`, `--check-prefix=NORMALIZED`, `--check-prefix=PRESERVED-BASIC`, `--check-prefix=PRESERVED-FILE2`, `--check-prefix=PRESERVED-MAIN`, and 6 more.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 25 RUN directive(s), 0 CHECK assertion(s), and 16 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `split-file`, `llvm-mc`, `clang`, `llvm-bolt`, `llvm-dwarfdump`, `FileCheck`, `not`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership.

## Test/Build Signals

Primary signals are successful execution of 25 RUN directive(s) and FileCheck matches such as:
- No explicit `CHECK` lines; success is determined by the `RUN` pipeline completing without diagnostics. Requirements: system-linux.
