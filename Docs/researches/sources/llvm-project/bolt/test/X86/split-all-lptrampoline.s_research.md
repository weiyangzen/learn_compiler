# Research: sources/llvm-project/bolt/test/X86/split-all-lptrampoline.s

## Purpose

`sources/llvm-project/bolt/test/X86/split-all-lptrampoline.s` tests `--split-strategy=all` in the presence of landing-pad trampoline code so splitting does not detach exception or trampoline blocks incorrectly. It is a X86 BOLT assembly lit test with 191 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `main`, `__gxx_personality_v0`, `DW.ref._ZTISt13runtime_error`, `DW.ref.__gxx_personality_v0`.
- Local labels and CFG anchors: `.LC0`, `.LC1`, `main`, `.LFB1265`, `.LEHB0`, `.LEHE0`, `.L13`, `.LEHB1`, and 22 more.
- Special sections/tables: `.rodata.str1.1`, `.gcc_except_table`, `.data.rel.local.DW.ref._ZTISt13runtime_error`, `.data.rel.local.DW.ref.__gxx_personality_v0`, `.note.GNU-stack`.
- Lit/BOLT options: `--filetype=obj`, `--print-only=main`, `--print-split`, `--split-eh`, `--split-functions`, `--split-strategy=all`, `--triple`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 4 RUN directive(s), 23 CHECK assertion(s), and 30 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; section/table layout changes can alter parser counts or relocation ownership; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 4 RUN directive(s) and FileCheck matches such as:
- `-------   HOT-COLD SPLIT POINT   -------`
- `.LFT0`
- `Landing Pads: .LBB0`
- `.LBB0`
