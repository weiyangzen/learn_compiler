# Research: sources/llvm-project/bolt/test/X86/lto-name-match.s

## Purpose

`sources/llvm-project/bolt/test/X86/lto-name-match.s` tests profile name matching for LTO-style suffixes such as `.llvm`, `.constprop`, `.lto_priv`, and `.__uniq` after symbol stripping. It is a X86 BOLT assembly lit test with 67 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `_start`, `foo.llvm.123`, `foo.constprop.123`, `foo.lto_priv.123`, `foo.__uniq.123`, `foo.__uniq.456.llvm.123`.
- Local labels and CFG anchors: `_start`, `LL_start_0`, `LL_start_1`, `LL_start_2`, `LL_start_3`, `LL_start_4`, `foo.llvm.123`, `foo.constprop.123`, and 3 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--data`, `--strip-unneeded`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 5 RUN directive(s), 2 CHECK assertion(s), and 11 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `link_fdata`, `llvm-strip`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 5 RUN directive(s) and FileCheck matches such as:
- `6 out of {{.*}} functions in the binary {{.*}} have non-empty execution profile`
- `profile for {{.*}} objects was ignored`
