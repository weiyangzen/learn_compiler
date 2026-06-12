# Research: sources/llvm-project/bolt/test/X86/cdsplit-call-scale.s

## Purpose
This test controls cdsplit aggressiveness with `--call-scale` and verifies when BOLT chooses two-way versus three-way hot/warm/cold function splitting.

## Important APIs/Data Structures
The important symbols are `chain` and `main`. Profile records mark hot calls from `main`, hot edges through `LLfast`, low-count chain blocks, and zero-count cold blocks.

## Control Flow
`chain` compares its input, takes a high-count fast path to `LLexit`, or traverses a chain of lower-count blocks before returning. `main` calls it once hot and once colder.

## Dependencies
The test depends on `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, `llvm-bolt`, and `FileCheck`.

## Integration Points
It exercises `--split-functions --split-strategy=cdsplit`, `--reorder-blocks=ext-tsp`, and printed split-point diagnostics.

## Risks
The heuristic must balance call-edge shortening against preserving likely fallthroughs. Excessive call scaling must not split a fallthrough edge to the most likely successor.

## Test/Build Signals
With `--call-scale=0.0`, only a hot/cold split is expected. With `1.0` and `1000.0`, output should show the warm region beginning near `.LFT1` and include the listed `.Ltmp*` blocks.

