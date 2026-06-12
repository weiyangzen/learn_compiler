# Research: sources/llvm-project/lld/test/ELF/debug-names-nonames.s

## Purpose
Ensures `--debug-names` emits an index only when at least one input contributes usable debug name data.

## Important APIs/Data Structures
Uses `Inputs/debug-names-a.s` as a named debug input and inline trivial objects without `.debug_names`.

## Control Flow
First link combines a debug-names input with a normal object and verifies a generated `.debug_names` header with one CU and two names. Second link uses only non-debug-name objects and verifies `.debug_names` is absent.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, `llvm-readelf`, and `FileCheck`; companion input is `Inputs/debug-names-a.s`.

## Integration Points
Covers debug-name generation gating and output-section suppression for empty name-index data.

## Risks
Always emitting empty `.debug_names` wastes space and may confuse consumers; failing to emit when one input has names loses accelerator data.

## Test/Build Signals
`out0` has a `.debug_names` header with CU count 1 and name count 2; `out1` has no `.debug_names` section.
