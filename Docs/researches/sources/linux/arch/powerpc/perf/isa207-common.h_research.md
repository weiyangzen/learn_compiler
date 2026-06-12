# Research: sources/linux/arch/powerpc/perf/isa207-common.h

## Purpose
This header defines the raw event bit layouts, constraint encodings, MMCR field helpers, sampling/source-decoding constants, and function prototypes shared by ISA 2.07+ PowerPC PMU implementations. It is the common encoding contract for Power8/9/10/11-style PMUs.

## Important APIs/data structures
- Event-layout macros such as `EVENT_*`, `p9_*`, and `p10_*` describe how perf `attr.config` and `attr.config1` bits map onto PMC selection, unit selection, thresholding, sampling, BHRB, and Power10-specific qualifiers.
- Constraint-layout macros such as `CNST_*`, `ISA207_ADD_FIELDS`, and `ISA207_TEST_ADDER` define the bit-packed resource model used by PMU schedulers to detect conflicts.
- MMCR helper macros such as `MMCR1_*`, `MMCRA_*`, `MMCR2_*`, and `MMCR3_SHIFT()` encode how event fields are written into PMU control registers.
- Sampling/source helpers such as `ISA207_SIER_*`, `P10_SIER2_*`, and the `PERF_MEM_S` aliases support memory profiling output decoding.
- Declares the shared functions implemented in `isa207-common.c`: `isa207_get_constraint()`, `isa207_compute_mmcr()`, `isa207_disable_pmc()`, `isa207_get_alternatives()`, `isa207_get_mem_data_src()`, `isa207_get_mem_weight()`, and `isa3XX_check_attr_config()`.

## Control flow
- This header contributes no runtime control flow directly. It shapes control flow in consumers by standardizing how they validate event encodings, compute constraints, and program MMCR registers.

## Dependencies
- Includes `linux/kernel.h`, `linux/perf_event.h`, `asm/firmware.h`, `asm/cputable.h`, and local `internal.h`.
- Consumed by `isa207-common.c` and PMU implementation files such as `power10-pmu.c`.

## Integration points
- Provides the common interface that allows PMU-specific files to delegate constraint solving and MMCR programming to shared helpers.
- Couples perf’s raw event ABI (`config`, `config1`, branch/sample flags) to Power ISA register programming details.
- The `MAX_ALT` and `MAX_PMU_COUNTERS` constants bound alternative-event tables and counter allocation logic used by higher-level PMU registrations.

## Risks
- The macro set is dense and architecture-version-sensitive; incorrect feature gating in callers can easily misinterpret event bits across POWER8/9/10 generations.
- Multiple overlapping bitfield definitions (`EVENT_*`, `p9_*`, `p10_*`) increase the risk of subtle ABI drift when new PMU generations reuse or repurpose bits.
- Constraint encoding is compact but non-obvious, so maintenance errors tend to produce scheduler conflicts rather than straightforward failures.

## Test/build signals
- Build signals are compile-time use of the macros and successful linkage of the declared helper functions.
- Runtime signals are indirect: correct PMU scheduling, valid MMCR programming, and correct perf memory-profile metadata depend on these definitions being consistent with hardware.
