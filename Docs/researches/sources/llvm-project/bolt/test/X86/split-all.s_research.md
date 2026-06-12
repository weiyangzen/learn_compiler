# Research: sources/llvm-project/bolt/test/X86/split-all.s

## Purpose

`sources/llvm-project/bolt/test/X86/split-all.s` validates function splitting with `--split-strategy=all`, checking hot/cold split markers, final CFG layout, and split-function metadata. It is a X86 BOLT assembly lit test with 84 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `chain`, `main`.
- Local labels and CFG anchors: `chain`, `.Lchain_entry`, `.Lfast`, `.Lchain_start`, `.Lchain1`, `.Lchain2`, `.Lchain3`, `.Lchain4`, and 4 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--filetype=obj`, `--print-only=chain`, `--print-split`, `--split-functions`, `--split-strategy=all`, `--triple`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 5 RUN directive(s), 19 CHECK assertion(s), and 12 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 5 RUN directive(s) and FileCheck matches such as:
- `Binary Function "chain"`
- `IsSplit     :`
- `{{ 1$}}`
- `{{^\.LBB00}}`
