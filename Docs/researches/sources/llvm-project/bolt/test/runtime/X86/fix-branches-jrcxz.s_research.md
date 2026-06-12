# Research: sources/llvm-project/bolt/test/runtime/X86/fix-branches-jrcxz.s

## Purpose
This regression test ensures BOLT does not crash or incorrectly invert an X86 `jrcxz` branch while reordering blocks.

## Important APIs and Data Structures
Important symbols are `main`, `test_function`, `jumptbl`, and branch label `.J1`. Inline `FDATA` directs BOLT to prefer a layout that would normally require changing branch direction.

## Control Flow
The test assembles an object, generates fdata, strips symbols, links, runs BOLT with `--reorder-blocks=ext-tsp --print-finalized`, and executes the output.

## Dependencies
It depends on x86_64 assembly, `link_fdata`, BOLT branch fixing, jump-table detection, and FileCheck.

## Integration Points
It integrates profile-driven block reordering with X86 branch instruction limitations.

## Risks
Unlike ordinary conditional branches, `jrcxz` has limited encodings and cannot always be inverted. Mishandling can crash BOLT or produce invalid control flow.

## Test/Build Signals
Signals are BOLT completing with `BOLT-INFO` and the rewritten program running successfully with arguments.
