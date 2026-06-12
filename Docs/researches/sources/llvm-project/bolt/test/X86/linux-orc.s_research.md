# Research: sources/llvm-project/bolt/test/X86/linux-orc.s

## Purpose

`sources/llvm-project/bolt/test/X86/linux-orc.s` tests ORC unwind table ingestion, function annotation, ORC printing, ORC dumping, skipped-function behavior, and retention of Linux unwind metadata around BOLT rewriting. It is a X86 BOLT assembly lit test with 171 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`, `foo`, `bar`, `linux_banner`.
- Local labels and CFG anchors: `_start`, `foo`, `.L1`, `.L2`, `.L3`, `bar`, `.L4`, `linux_banner`.
- Special sections/tables: `.orc_unwind`, `.orc_unwind_ip`, `__ksymtab`, `__ksymtab_gpl`.
- Lit/BOLT options: `--bolt-info=0`, `--check-prefix=CHECK-ORC`, `--dump-orc`, `--image-base=0xffffffff80000000,--no-dynamic-linker,--no-eh-frame-hdr`, `--keep-nops=0`, `--print-normalized`, `--print-orc`, `--skip-funcs=bar`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 12 RUN directive(s), 22 CHECK assertion(s), and 8 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 12 RUN directive(s) and FileCheck matches such as:
- `BOLT-INFO: ORC unwind information:`
- `{sp: 8, bp: 0, info: 0x5}: _start`
- `{terminator}`
- `{sp: 8, bp: 0, info: 0x5}: foo` Requirements: system-linux.
