# Research: sources/llvm-project/bolt/test/X86/lite-mode-target-expr.s

## Purpose

`sources/llvm-project/bolt/test/X86/lite-mode-target-expr.s` tests lite-mode symbol selection and target-expression relocation handling when BOLT rewrites `_start` but leaves a referenced cold function outside the selected function set. It is a X86 BOLT assembly lit test with 33 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `cold`, `_start`.
- Local labels and CFG anchors: `cold`, `_start`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--disassemble-symbols=_start`, `--disassemble-symbols=cold`, `--funcs=_start`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 5 RUN directive(s), 5 CHECK assertion(s), and 2 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `clang`, `llvm-bolt`, `llvm-objdump`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 5 RUN directive(s) and FileCheck matches such as:
- `[[#%x,ADDR:]] <_start>:`
- `<cold>:`
- `movl $0x[[#ADDR - 1]], %ecx`
- `movl $0x[[#ADDR]], %ecx`
