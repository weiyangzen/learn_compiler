# Research: sources/linux/tools/testing/selftests/powerpc/pmu/sampling_tests/misc.h

## Purpose
Declares sampling-test constants, global event-code masks/shifts, helper prototypes, and inline accessors for MMCR/MMCRA fields.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct event`.
- Important functions/entry points: `get_mmcr0_fc56()`, `get_mmcr0_pmccext()`, `get_mmcr0_pmao()`, `get_mmcr0_cc56run()`, `get_mmcr0_pmcjce()`, `get_mmcr0_pmc1ce()`, `get_mmcr0_pmae()`, `get_mmcr1_pmcxsel()`, `get_mmcr1_unit()`, `get_mmcr1_comb()`, `get_mmcr1_cache()`, `get_mmcr1_rsq()`, plus additional local helpers.
- Important macros/constants: `POWER11`, `POWER10`, `POWER9`, `PERF_POWER9_MASK`, `PERF_POWER10_MASK`, `PERF_POWER11_MASK`, `MMCR0_FC56`, `MMCR0_PMCCEXT`, `MMCR1_RSQ`, `BHRB_DISABLE`, `EV_CODE_EXTRACT`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.

## Control Flow
Helper control flow starts with platform/PVR detection, initializes event-code masks, maps perf sample buffers, walks records, then decodes selected interrupt registers.

## Dependencies
- Direct includes: `<sys/stat.h>`, `"../event.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `../event.h`.
- Depends on Linux perf_event ABI definitions and kernel PMU support exposed to userspace.
- Depends on mmap/mprotect behavior for sample buffers, shared synchronization memory, or protected-page fault tests.

## Integration Points
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.
- Integrates with `sampling_tests/misc.*` for platform checks, event-code extraction, sample-buffer parsing, and register decoding.
- The file belongs to `pmu/sampling_tests`; those tests share `event.c` and `misc.c` for PMU sampling functionality.

## Risks
- Raw PMU event encodings are architecture- and platform-specific; incorrect PVR/HWCAP gating can turn a valid test into a false failure.
- mmap buffer parsing and protected-page tests depend on page size, memory ordering, and correct signal/fault metadata.

## Test/Build Signals
- A useful run signal is at least one collected perf sample with decoded interrupt registers matching the expected MMCR/MMCRA field values, or an explicit unsupported-platform skip.
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.
