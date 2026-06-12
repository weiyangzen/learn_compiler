# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/gaudi2_special_blocks.h

## Purpose
This auto-generated header supplies a static topology description of special Gaudi2 hardware blocks. It is a data source for building discovery tables over functional units such as TPC, HMMU, MME, routers, PDMA, CPU, PMMU, HBM, and NIC blocks.

## Important APIs/Data Structures
- `GAUDI2_SPECIAL_BLOCKS` is a macro that expands to a brace-enclosed list of 8-field tuples.
- Each tuple begins with a `GAUDI2_BLOCK_TYPE_*` discriminator and a base address, followed by positional numeric parameters that describe replication count and layout characteristics.
- The table covers major subsystems including compute blocks, memory hierarchy blocks, PSOC/PLL/CPU infrastructure, data movers, router fabrics, ARC farm regions, HBM controllers, and NIC debug/performance regions.

## Control Flow
There is no executable logic in the header. Consumer code usually expands `GAUDI2_SPECIAL_BLOCKS` into a static array initializer, then iterates the descriptors to enumerate blocks, construct MMIO mappings, or apply per-block logic based on type and address pattern. The ordered list effectively encodes the discovery flow.

## Dependencies
The macro depends on external definitions of `GAUDI2_BLOCK_TYPE_*` and on a consumer-side struct layout that matches the tuple ordering. Because the fields are positional, the meaning lives outside this file.

## Integration Points
- Hardware-topology initialization code.
- Debug, telemetry, and register-dump paths that need enumerated block ranges.
- Any redundancy/binning or special-case logic keyed by block type and base address.

## Risks
- The tuple schema is opaque here; any consumer-side struct drift will silently corrupt interpretation.
- Auto-generated address data must stay aligned with the ASIC revision.
- Because the table is large and hand-unfriendly, review of regenerated diffs can miss subtle topology changes.

## Test/Build Signals
Build success depends on tuple-to-struct compatibility. Runtime validation should confirm expected block counts, representative base addresses per subsystem, and successful iteration over replicated ranges such as TPC, EDMA, HBM, and NIC regions.
