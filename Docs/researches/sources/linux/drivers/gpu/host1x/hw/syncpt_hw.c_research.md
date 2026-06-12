# Research: sources/linux/drivers/gpu/host1x/hw/syncpt_hw.c

## Purpose
Implements hardware syncpoint register operations instantiated for each host1x generation.

## Important APIs/data structures
Provides `host1x_syncpt_ops` for restoring syncpoint and waitbase values, loading hardware min values, CPU increments, assigning syncpoints to channels, and enabling HW6+ protection.

## Control flow
Restore writes cached min/base values to hardware. Load reads live registers into atomic min values using compare-exchange and checks max sanity. CPU increment writes the relevant increment bit after validating non-client-managed idle state. HW6+ assignment writes channel ownership and protection can be enabled through hypervisor registers.

## Dependencies
Depends on sync/hypervisor register macros, generic syncpoint helpers, and host MMIO accessors.

## Integration points
Called by syncpoint core, channel submit setup, timeout recovery, and runtime PM save/restore paths.

## Risks
Min/max wrap comparisons, idle validation, and HW6+ protection assignment are correctness and isolation-sensitive. Waitbase support is absent on HW7+, so callers must tolerate no-op base operations.

## Test/build signals
Runtime signals include correct syncpoint waits, no max/min sanity errors, CPU increments during recovery, and protected syncpoint ownership on HW6+.
