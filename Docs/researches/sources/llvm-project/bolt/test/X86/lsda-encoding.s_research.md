# Research: sources/llvm-project/bolt/test/X86/lsda-encoding.s

## Purpose

`sources/llvm-project/bolt/test/X86/lsda-encoding.s` exercises LSDA and exception-table encoding under small and large code models, including forced and disabled large-code-model behavior for exception metadata references. It is a X86 BOLT assembly lit test with 112 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `foo`, `_start`, `large_func`.
- Local labels and CFG anchors: `foo`, `_start`, `.Lfunc_begin0`, `.Ltmp0`, `.Ltmp1`, `.LLP0`, `.LLP1`, `.Lfunc_end0`, and 4 more.
- Special sections/tables: `.gcc_except_table`, `.ltext`.
- Lit/BOLT options: `--check-prefix=CHECK-BOLT`, `--check-prefix=CHECK-DISABLED`, `--check-prefix=CHECK-EH`, `--check-prefix=CHECK-FORCED`, `--defsym`, `--eh-frame`, `--large-code-model`, `--large-code-model=0`, and 2 more.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 20 RUN directive(s), 8 CHECK assertion(s), and 12 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `ld.lld`, `llvm-bolt`, `FileCheck`, `llvm-dwarfdump`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 20 RUN directive(s) and FileCheck matches such as:
- `enabling large code model`
- `Disable large code model with --large-code-model=0, overriding`
- `enabling large code model`
- `--large-code-model flag forces large code model on a binary` Requirements: system-linux.
