# Research: sources/llvm-project/bolt/test/X86/shared_object_entry.s

## Purpose

`sources/llvm-project/bolt/test/X86/shared_object_entry.s` checks that BOLT preserves and reports a shared-object entry point that names a cold function fragment used as the ELF entry symbol. It is a X86 BOLT assembly lit test with 38 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `func1.cold.1`, `func1`.
- Local labels and CFG anchors: `func1.cold.1`, `.L1`, `.L2`, `func1`, `.L3`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--emit-relocs`, `--entry=func1.cold.1`, `--input-file`, `--shared`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 8 RUN directive(s), 2 CHECK assertion(s), and 5 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `ld.lld`, `llvm-bolt`, `llvm-readelf`, `llvm-nm`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 8 RUN directive(s) and FileCheck matches such as:
- `Entry point address: 0x[[#%X,ENTRY:]]`
- `[[#%x,ENTRY]] {{.*}} func1.cold.1`
