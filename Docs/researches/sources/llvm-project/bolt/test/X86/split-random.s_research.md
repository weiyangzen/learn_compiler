# Research: sources/llvm-project/bolt/test/X86/split-random.s

## Purpose

`sources/llvm-project/bolt/test/X86/split-random.s` tests random split strategies with a deterministic seed, ensuring one-block functions are not split and eligible two-block functions are split reproducibly. It is a X86 BOLT assembly lit test with 50 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `single_block`, `two_block`, `main`.
- Local labels and CFG anchors: `single_block`, `two_block`, `.L3`, `.L4`, `main`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--bolt-seed=7`, `--filetype=obj`, `--print-finalized`, `--print-only=two_block`, `--split-functions`, `--split-strategy=random2`, `--split-strategy=randomN`, `--triple`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 10 RUN directive(s), 3 CHECK assertion(s), and 5 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 10 RUN directive(s) and FileCheck matches such as:
- `Binary Function "two_block"`
- `IsSplit     :`
- `{{ 1$}}`
