# Research: sources/llvm-project/bolt/test/X86/dwarf5-addr-section-reuse.s

## Purpose

This driver test checks that BOLT preserves `.debug_addr` entry sharing for unmodified DWARF5 compile units that originally share the same `DW_AT_addr_base`.

## Important APIs/Data Structures

- `DW_AT_addr_base` points a CU at its contribution in `.debug_addr`.
- Three external assembly inputs are assembled as DWARF5 objects and linked into one executable.
- `llvm-bolt --update-debug-sections --debug-thread-count=4 --cu-processing-batch-size=4` exercises parallel CU processing.
- `llvm-dwarfdump --debug-info` provides pre- and post-BOLT `DW_AT_addr_base` values.

## Control Flow

The RUN lines assemble `Inputs/dwarf5-main-addr-section-reuse.s`, `Inputs/dwarf5-helper1-addr-section-reuse.s`, and `Inputs/dwarf5-helper2-addr-section-reuse.s`, link them, and verify all three pre-BOLT CUs share address base `0x00000008`. After BOLT updates debug sections with multi-threaded CU processing, FileCheck expects the first and third CUs still to use `0x00000008`, while the modified middle CU uses a new base `0x00000018`.

## Dependencies

The listed file depends on the three named input assembly files, Linux, DWARF5 `.debug_addr`, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This test integrates with BOLT's DWARF5 address table emission, CU modification detection, and threaded debug-info processing. It verifies that regenerating one CU's address table does not force unnecessary duplication for other CUs that can still share an existing `.debug_addr` entry.

## Risks

Parallel CU processing can expose ordering or sharing bugs. If BOLT assigns new address bases nondeterministically, the fixed postcheck offsets could fail. Conversely, excessive reuse could make a modified CU point at stale addresses.

## Test/Build Signals

The precheck must show three `DW_AT_addr_base (0x00000008)` entries. The postcheck must show the sequence `0x00000008`, `0x00000018`, `0x00000008`, demonstrating selective address-base regeneration.
