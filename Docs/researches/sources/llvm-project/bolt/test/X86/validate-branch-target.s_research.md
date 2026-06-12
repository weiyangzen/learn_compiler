# Research: sources/llvm-project/bolt/test/X86/validate-branch-target.s

## Purpose

`sources/llvm-project/bolt/test/X86/validate-branch-target.s` verifies BOLT diagnostics for corrupted branch targets that land on invalid instruction boundaries, covering internal and external target cases. It is a X86 BOLT assembly lit test with 33 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `internal_corrupt`, `external_corrupt`, `external_func`.
- Local labels and CFG anchors: `internal_corrupt`, `data_in_code`, `external_corrupt`, `external_func`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--check-prefix=CHECK-TARGETS`.

## Control Flow

The lit flow assembles or compiles the fixture, links a small executable or shared object, optionally generates profile data, then runs BOLT/perf2bolt/object tools and checks stdout, stderr, disassembly, or metadata dumps. The assembly labels form the CFG or metadata table being tested. This source has 4 RUN directive(s), 2 CHECK assertion(s), and 4 label(s) used as branch targets, data anchors, or function symbols.

## Dependencies

LLVM lit, FileCheck, llvm-mc, clang or clang++, ld.lld, llvm-bolt, and LLVM object utilities as named in the RUN lines. Tools observed in RUN lines: `llvm-mc`, `clang`, `llvm-bolt`, `FileCheck`.

## Integration Points

Integrates with the BOLT X86 lit suite. The file supplies a reproducible object/binary fixture and validates a narrow optimizer, metadata parser, profile reader, debug-info updater, or ELF handling behavior through FileCheck.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 4 RUN directive(s) and FileCheck matches such as:
- `BOLT-WARNING: corrupted control flow detected in function external_corrupt: an external branch/call targets an invalid instruction in function external_func at address 0x{{[0-9a-f]+}}; ignoring both functions`
- `BOLT-WARNING: corrupted control flow detected in function internal_corrupt: an internal branch/call targets an invalid instruction at address 0x{{[0-9a-f]+}}; ignoring this function` Requirements: system-linux.
