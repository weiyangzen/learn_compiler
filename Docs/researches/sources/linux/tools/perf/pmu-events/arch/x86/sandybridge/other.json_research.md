# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/other.json

## Purpose

This file defines a small set of Sandy Bridge events that do not fit cleanly into the cache, pipeline, front-end, floating-point, memory, or virtual-memory files. Its five records cover privilege-level cycle accounting, hardware prefetch demand-L1 misses, and split-lock or uncached-lock duration.

## Important APIs and Data Structures

The file is a JSON array of core event records with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `SampleAfterValue`, and counter qualifier fields. The event families are `CPL_CYCLES`, `HW_PRE_REQ`, and `LOCK_CYCLES`.

`CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, and `CPL_CYCLES.RING123` use counter masks and edge detection to distinguish cycles and transitions by privilege level. `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` captures duration of split-lock or uncacheable-lock behavior.

## Control Flow

The file is declarative. The consuming path reads these records into perf aliases and preserves modifier fields such as `CounterMask` and `EdgeDetect` so that the alias semantics match cycle or transition conditions.

## Dependencies

The events depend on the Sandy Bridge core counter model in `counter.json`. `CPL_CYCLES` records integrate conceptually with system and OS metrics in `snb-metrics.json`, while lock and prefetch records complement cache and pipeline files when investigating stalls or memory-system side effects.

## Integration Points

These aliases are direct perf events and supplemental metric inputs. The privilege-level cycle events support kernel/user split analysis, while lock and prefetch events provide additional signals for diagnosing synchronization and data-cache behavior. They connect to metric groups such as `OS`, `LockCont`, and `Prefetches` through the broader Sandy Bridge metric vocabulary.

## Risks

Because the file is small, missing or malformed records can remove entire diagnostic categories. Events with `EdgeDetect` and `CounterMask` are sensitive to modifier preservation. The lock event name is specific and should not be conflated with the cache-file `LOCK_CYCLES.CACHE_LOCK_DURATION` alias.

## Test and Build Signals

The file should parse as a JSON array of five objects. Checks should confirm that cycle/transition modifier fields survive metadata generation, that all event names are unique within the Sandy Bridge event set, and that counter references are compatible with the core PMU capacities from `counter.json`.
