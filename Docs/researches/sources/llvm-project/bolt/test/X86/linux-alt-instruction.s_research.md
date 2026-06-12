# Research: sources/llvm-project/bolt/test/X86/linux-alt-instruction.s

## Purpose

`sources/llvm-project/bolt/test/X86/linux-alt-instruction.s` models Linux kernel alternative-instruction metadata and verifies that BOLT detects a kernel binary, parses alternative entries with both legacy and pad-length layouts, and annotates the affected instructions. It is a X86 BOLT assembly lit test with 156 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`, `linux_banner`.
- Local labels and CFG anchors: `_start`, `.L0`, `.L1`, `.A0`, `.A1`, `.A2`, `.Ae`, `linux_banner`.
- Special sections/tables: `.altinstr_replacement`, `.altinstructions`, `.orc_unwind`, `.orc_unwind_ip`, `__ksymtab`, `__ksymtab_gpl`.
- Lit/BOLT options: `--alt-inst-feature-size=2`, `--alt-inst-feature-size=4`, `--alt-inst-has-padlen`, `--defsym`, `--image-base=0xffffffff80000000,--no-dynamic-linker,--no-eh-frame-hdr,--no-pie`, `--print-cfg`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 21 RUN directive(s), 11 CHECK assertion(s), and 8 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`, `FileCheck`, `not`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 21 RUN directive(s) and FileCheck matches such as:
- `BOLT-INFO: Linux kernel binary detected`
- `BOLT-INFO: parsed 3 alternative instruction entries`
- `Binary Function "_start"`
- `rdtsc` Requirements: system-linux.
