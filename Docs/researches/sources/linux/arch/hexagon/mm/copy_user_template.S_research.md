# Research: sources/linux/arch/hexagon/mm/copy_user_template.S

## Purpose
This file is the shared assembly template behind both Hexagon raw user-copy directions. It centralizes the aligned bulk-copy logic, tail handling, and fault-recovery structure so `copy_from_user.S` and `copy_to_user.S` can differ only in wrapper definitions.

## Important APIs/Data Structures
The template expects the includer to define register aliases and `FUNCNAME`, then emits the full copy routine with labels covering 8-byte, 4-byte, 2-byte, and 1-byte transfer paths plus exception fixups. The label naming pattern around `8080`, `4180`, `2190`, and similar values documents the structured fault-handling lattice.

## Control Flow
Execution enters through `FUNCNAME`, classifies length and alignment, performs bulk copies when possible, and cascades through progressively smaller transfer units for the tail. Fault paths branch to fixup labels that compute remaining bytes and return cleanly instead of crashing the kernel.

## Dependencies
The template depends on inclusion-time macro definitions from the wrapper files and on architecture exception-table conventions. It also relies on the Hexagon instruction set supporting the staged load/store strategy encoded here.

## Integration Points
`copy_from_user.S` and `copy_to_user.S` are direct integration points, while higher-level uaccess APIs use the instantiated symbols indirectly. Because the same template serves both directions, changes here affect the entire raw user-copy layer.

## Risks
Template bugs are amplified across both copy directions. The dense label-based structure also makes maintenance risky because a small branch-target mistake can break either correctness or fault recovery in subtle ways.

## Test/Build Signals
Build signals come from successful assembly of both wrapper files. Runtime validation should include alignment variation, short copies, large copies, and both source-fault and destination-fault scenarios.
