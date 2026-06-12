# Research: sources/llvm-project/bolt/test/X86/zero-sized-object.s

## Purpose

`sources/llvm-project/bolt/test/X86/zero-sized-object.s` guards relocation handling around zero-sized or duplicated data objects referenced from code, ensuring BOLT prints valid CFG operands. It is a X86 BOLT assembly lit test with 137 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `inc_dup`, `A`, `main`.
- Local labels and CFG anchors: `.LC0`, `.LC1`, `.LC2`, `.LC3`, `.LC4`, `.LC5`, `inc_dup`, `.LFB0`, and 16 more.
- Special sections/tables: `.rodata`, `.note.GNU-stack`.
- Lit/BOLT options: `--print-cfg`, `--print-only=main`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 5 RUN directive(s), 2 CHECK assertion(s), and 24 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 5 RUN directive(s) and FileCheck matches such as:
- `Binary Function "main" after building cfg`
- `movl    A+{{.*}}(%rip), %eax` Requirements: system-linux.
