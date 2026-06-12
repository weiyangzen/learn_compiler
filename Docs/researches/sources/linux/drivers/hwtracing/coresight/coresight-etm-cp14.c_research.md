# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm-cp14.c

## Purpose
This file provides CP14-backed ETM register access helpers for systems where ETM registers are accessed through ARM coprocessor instructions rather than MMIO. It maps ETM logical register offsets to architecture-specific `etm_read()` and `etm_write()` operations.

## Important APIs and Data Structures
- `etm_readl_cp14(u32 reg, unsigned int *val)` reads a supported ETM register and returns `-EINVAL` for unsupported offsets.
- `etm_writel_cp14(u32 reg, u32 val)` writes a supported ETM register and returns `-EINVAL` for unsupported offsets.
- The switch tables cover ETM control/status, trigger, trace enable, address comparators, counters, sequencer events, external outputs, context ID comparators, implementation-specific registers, sync, ID, extended input, timestamp, aux, trace ID, VMID, OS lock/status, and power registers.

## Control Flow
Callers pass an ETM register offset macro. The read helper switches on that offset, executes the matching CP14 `etm_read()` macro, stores the value, and returns success. The write helper switches on the offset, executes the matching `etm_write()` macro, and returns success. Unsupported registers are rejected without issuing CP14 access.

## Dependencies
It depends on `asm/hardware/cp14.h` for `etm_read()` and `etm_write()` and on `coresight-etm.h` for ETM register offset macros. It is architecture-specific and relevant to older ETM implementations with CP14 access.

## Integration Points
ETM driver code can use these helpers as an alternate register access backend when MMIO access is not appropriate. The register namespace matches other ETM code, allowing higher-level ETM logic to request reads/writes by standard offset macros.

## Risks
The long switch tables must stay synchronized with ETM register macro definitions; missing cases make otherwise valid registers inaccessible. Writes intentionally support fewer registers than reads, so callers must handle `-EINVAL`. CP14 access is CPU-local and architecture-sensitive, so calls must occur in a context where the target ETM registers are accessible.

## Test and Build Signals
Build coverage requires ARM CP14 ETM support and matching ETM headers. Runtime signals include successful ETM probe/use on CP14-access systems, valid readbacks from ID/control registers, successful programming of trace control registers, and graceful `-EINVAL` handling for unsupported offsets.
