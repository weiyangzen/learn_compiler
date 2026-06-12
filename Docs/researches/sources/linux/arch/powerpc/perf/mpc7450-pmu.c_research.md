# Research: sources/linux/arch/powerpc/perf/mpc7450-pmu.c

## Purpose
This file implements PMU support for the MPC7450 processor family. It provides event classification, threshold handling, PMC allocation, MMCR programming, generic/cache event mappings, and early boot registration for a non-POWER Book3S/FSL-style PMU.

## Important APIs/data structures
- `mpc7450_classify_event()` partitions events into classes based on how constrained their PMC placement is.
- `mpc7450_threshold_use()` determines whether an event uses threshold fields and whether threshold multiplicity bits matter.
- `pmcbits`, `classbits`, and `classmap` encode constraint and placement data for the six counters.
- `mpc7450_get_constraint()` translates an event into a packed mask/value constraint, including threshold state.
- `event_alternatives` and `mpc7450_get_alternatives()` expose equivalent encodings for certain cache/snoop/interrupt events.
- `mpc7450_compute_mmcr()` performs class-ordered PMC assignment and writes the needed PMCSEL/threshold state into `MMCR0`, `MMCR1`, and `MMCR2`.
- `mpc7450_pmu` is the registered `struct power_pmu`.

## Control flow
- `mpc7450_get_constraint()` first classifies the event, then either pins it to a specific PMC constraint or applies a broader class constraint. If thresholding is in use, it folds the threshold value and multiplicity bit into the constraint tuple.
- `mpc7450_get_alternatives()` expands static alternatives from the table so the scheduler can pick an equivalent encoding.
- `mpc7450_compute_mmcr()` counts how many events belong to each specificity class, then allocates PMCs from most constrained to least constrained so generic events use the remaining counters. It also sets threshold bits and places PMCSEL fields into either `MMCR0` or `MMCR1` depending on the counter number.
- `init_mpc7450_pmu()` matches several PVR versions for the 7450/7455/7447/7447A/7448 family and registers the PMU using `early_initcall()`.

## Dependencies
- Linux perf core, `asm/reg.h`, `asm/cputable.h`, and the PowerPC PMU registration path.
- Uses 32-bit PMU register conventions where `mmcra` is mirrored from `mmcr2`.

## Integration points
- Registers the PMU as `MPC7450 family` early in boot.
- Provides generic and cache perf event mappings compatible with the common PowerPC perf layer despite the distinct MPC7450 event model.
- Uses the same `struct power_pmu` interface as the POWER-family backends, which lets the common perf infrastructure schedule it uniformly.

## Risks
- The class-based allocator depends on the correctness of `mpc7450_classify_event()`; a misclassification can cause avoidable scheduling failures or invalid MMCR programming.
- Threshold handling is compactly encoded and easy to misapply, especially because multiplicity uses a separate high bit.
- This backend spans several related PVRs, so subtle family differences might be hidden behind shared tables.

## Test/build signals
- Build signals include successful `early_initcall(init_mpc7450_pmu)` linkage and compilation of the static placement tables.
- Runtime signals include PMU registration on supported MPC7450-family PVRs and correct generic/cache event behavior in perf.
- Failure signals include `-ENODEV` on unsupported PVRs and MMCR computation failure when more events are requested than the class/PMC constraints allow.
