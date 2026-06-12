# Research: sources/llvm-project/bolt/test/X86/linux-static-keys.s

## Purpose

`sources/llvm-project/bolt/test/X86/linux-static-keys.s` checks Linux static-key jump-table parsing, including stripped objects, profile matching, and static-key annotations on branch/nop sites. It is a X86 BOLT assembly lit test with 99 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`, `foo`, `__start___jump_table`, `__stop___jump_table`, `linux_banner`.
- Local labels and CFG anchors: `_start`, `.L0`, `L1`, `L2`, `foo`, `__start___jump_table`, `__stop___jump_table`, `fake_static_key`, and 1 more.
- Special sections/tables: `__ksymtab`, `__ksymtab_gpl`.
- Lit/BOLT options: `--bolt-info=0`, `--check-prefix=CHECK-FDATA`, `--data`, `--image-base=0xffffffff80000000,--no-dynamic-linker,--no-eh-frame-hdr`, `--keep-nops=0`, `--print-normalized`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 11 RUN directive(s), 11 CHECK assertion(s), and 9 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 11 RUN directive(s) and FileCheck matches such as:
- `llvm-bolt %t.out -o %t.out.1 --print-normalized 2>&1 | FileCheck %s`
- `BOLT-INFO: Linux kernel binary detected`
- `BOLT-INFO: parsed 2 static keys jump entries`
- `Binary Function "_start"` Requirements: system-linux.
