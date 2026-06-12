# Research: sources/linux/drivers/md/dm-vdo/logical-zone.h

## Purpose
`logical-zone.h` defines the logical-zone data structures and APIs that bind logical block operations, flush generation tracking, admin state, and allocation-zone selection to VDO logical threads.

## Important APIs and Data Structures
- `struct logical_zone` contains completion state, owning `logical_zones`, zone/thread identity, `lbn_operations` map, block-map zone pointer, flush generation counters, active write list, admin state, physical allocation zone, allocation count, and a linked `next` zone pointer.
- `struct logical_zones` stores the owner `vdo`, action manager, count, and flexible array of zones.
- Declared APIs cover make/free, drain/resume, generation increment, generation lock acquire/release, next physical allocation zone, and debug dump.

## Control Flow
- Logical zones are created as a set, initialized per VDO thread configuration, and then controlled through action-manager operations.
- Data VIOs interact with a specific logical zone to record write generations and release them when writes complete.
- Allocation zone selection is stateful per logical zone.

## Dependencies
- Includes Linux lists, `admin-state`, `int-map`, and VDO `types`.
- Forward declares `struct physical_zone` but relies on wider VDO type declarations for completions and data VIOs.

## Integration Points
- Used by write path, block map, flush code, and VDO administrative suspend/resume.
- The exposed struct layout lets neighboring modules access fields directly, especially data VIO logical state.

## Risks
- Direct field access increases coupling to implementation invariants such as list membership and generation updates.
- `oldest_active_generation` is explicitly cross-thread visible; users must preserve the implementation's concurrency assumptions.

## Test/Build Signals
- Compile tests should cover all modules that touch `struct logical_zone` fields.
- Runtime tests should validate state transitions across normal, draining, and resuming states.
