# Research: sources/linux/tools/testing/selftests/powerpc/pmu/sampling_tests/misc.c

## Purpose
Implements shared PMU sampling-test support for platform detection, event-code bitfield extraction, mmap sample parsing, and interrupt-register lookup.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct event`, `struct perf_event_header`, `struct perf_event_mmap_page`, `struct perf_branch_entry`.
- Important functions/entry points: `init_ev_encodes()`, `perf_get_platform_reg_mask()`, `check_extended_regs_support()`, `platform_check_for_tests()`, `check_pvr_for_sampling_tests()`, `collect_samples()`, `__perf_reg_mask()`, `get_reg_value()`, `get_thresh_cmp_val()`, `auxv_generic_compat_pmu()`, `check_for_generic_compat_pmu()`, `check_for_compat_mode()`.
- Important macros/constants: `PAGE_SIZE`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.
- Touches Linux perf ABI objects such as `struct perf_event_attr`, raw PMU `config` values, sampling fields, breakpoint fields, or `perf_event_open`.
- Reads or writes PowerPC SPRs through `mfspr()`/`mtspr()` for MMCR, PMC, BESCR, EBB, or PVR state.

## Control Flow
Helper control flow starts with platform/PVR detection, initializes event-code masks, maps perf sample buffers, walks records, then decodes selected interrupt registers. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<unistd.h>`, `<sys/syscall.h>`, `<string.h>`, `<stdio.h>`, `<sys/ioctl.h>`, `<sys/mman.h>`, `<stdlib.h>`, `<ctype.h>`, `"misc.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `misc.h`.
- Depends on Linux perf_event ABI definitions and kernel PMU support exposed to userspace.
- Depends on mmap/mprotect behavior for sample buffers, shared synchronization memory, or protected-page fault tests.

## Integration Points
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.
- Integrates with `sampling_tests/misc.*` for platform checks, event-code extraction, sample-buffer parsing, and register decoding.
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.
- The file belongs to `pmu/sampling_tests`; those tests share `event.c` and `misc.c` for PMU sampling functionality.

## Risks
- Raw PMU event encodings are architecture- and platform-specific; incorrect PVR/HWCAP gating can turn a valid test into a false failure.
- Counter overflow timing is workload-sensitive and can be affected by scheduling, privilege filters, or PMU freeze bits.
- mmap buffer parsing and protected-page tests depend on page size, memory ordering, and correct signal/fault metadata.

## Test/Build Signals
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
- A useful run signal is at least one collected perf sample with decoded interrupt registers matching the expected MMCR/MMCRA field values, or an explicit unsupported-platform skip.
