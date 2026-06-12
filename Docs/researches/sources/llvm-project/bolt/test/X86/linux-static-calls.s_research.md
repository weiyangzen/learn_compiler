# Research: sources/llvm-project/bolt/test/X86/linux-static-calls.s

## Purpose

`sources/llvm-project/bolt/test/X86/linux-static-calls.s` tests Linux static-call-site parsing between `__start_static_call_sites` and `__stop_static_call_sites`, annotating both call and jump static-call sites. It is a X86 BOLT assembly lit test with 68 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`, `foo`, `__start_static_call_sites`, `__stop_static_call_sites`, `linux_banner`.
- Local labels and CFG anchors: `_start`, `.L0`, `.L1`, `foo`, `__start_static_call_sites`, `__stop_static_call_sites`, `linux_banner`.
- Special sections/tables: `__ksymtab`, `__ksymtab_gpl`.
- Lit/BOLT options: `--bolt-info=0`, `--image-base=0xffffffff80000000,--no-dynamic-linker,--no-eh-frame-hdr`, `--keep-nops=0`, `--print-normalized`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 6 RUN directive(s), 5 CHECK assertion(s), and 7 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 6 RUN directive(s) and FileCheck matches such as:
- `BOLT-INFO: Linux kernel binary detected`
- `BOLT-INFO: parsed 2 static call entries`
- `Binary Function "_start"`
- `callq foo           # {{.*}} StaticCall: 1` Requirements: system-linux.
