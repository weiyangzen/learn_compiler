# Research: sources/linux/arch/powerpc/perf/ppc970-pmu.c

## Purpose
Implements perf PMU support for PPC970/970FX/970MP/970GX processors. Unlike the ISA 2.07 backends, it contains custom event-constraint and MMCR programming logic for the older eight-counter PMU.

## Important APIs/Data Structures
- Raw-event encoding macros such as `PM_PMC_SH`, `PM_UNIT_SH`, and MMCR field shifts.
- `direct_marked_event[]`: identifies direct encodings that require marked-instruction sampling.
- `unit_cons[][]`: masks/values used by `p970_get_constraint()`.
- `p970_compute_mmcr()`: assigns PMCs, muxes bus lanes, and emits `mmcr0/mmcr1/mmcra`.
- `struct power_pmu ppc970_pmu`: perf backend registration object.

## Control Flow
- Decodes raw event fields to determine fixed PMC usage, unit selection, byte lane routing, and special selector bits.
- `p970_get_constraint()` translates an event into a scheduling mask/value pair for the perf core.
- `p970_compute_mmcr()` performs a two-pass allocation: first counts unit and PMC-group usage, then assigns PMCs and programs MMCR fields.
- Marked events enable `MMCRA_SAMPLE_ENABLE`.
- `init_ppc970_pmu()` registers only on supported 970-family PVRs.

## Dependencies
- Perf powerpc interfaces for `struct mmcr_regs`, `register_power_pmu()`, and scheduling constraints.
- SPR accessors for PVR detection.

## Integration Points
- Serves as the architecture PMU implementation for older 970 systems.
- Exposes generic and cache event mappings to the perf core.
- Interacts with generic perf event scheduling via explicit constraint masks.

## Risks
- The custom allocator is sensitive to unit/bus-lane conflicts; mistakes produce unschedulable or miscounting events.
- Marked-event detection is partly heuristic and table-based.
- No shared helper layer reduces reuse but increases maintenance burden.

## Test/Build Signals
- Build signal is successful compilation of the custom MMCR programming path.
- Runtime signals include successful PMU registration on 970-class CPUs and stable event scheduling for mixed direct/bus events.
