# Research: sources/llvm-project/bolt/test/X86/patch-ignored.s

## Purpose

`sources/llvm-project/bolt/test/X86/patch-ignored.s` verifies that BOLT warns about and skips a function with patch-like internal control flow while leaving its object-code branch structure visible in objdump output. It is a X86 BOLT assembly lit test with 44 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `internal_call`, `_start`.
- Local labels and CFG anchors: `internal_call`, `.L1`, `.L2`, `_start`, `.L0`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix=CHECK-OBJDUMP`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 3 RUN directive(s), 8 CHECK assertion(s), and 5 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `clang`, `llvm-bolt`, `FileCheck`, `llvm-objdump`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 3 RUN directive(s) and FileCheck matches such as:
- `BOLT-WARNING: will skip the following function`
- `internal_call`
- `<internal_call>:`
- `jmp`
