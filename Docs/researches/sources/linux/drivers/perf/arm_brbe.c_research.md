# Research: sources/linux/drivers/perf/arm_brbe.c

## Purpose
`arm_brbe.c` provides Branch Record Buffer Extension support for the Arm CPU PMU. It probes BRBE availability, validates perf branch sample filters, programs BRBE filtering registers, invalidates branch records, and converts raw BRBE records into perf branch stack entries.

## Important APIs/Data Structures
The exported functions are `brbe_probe()`, `brbe_num_branch_records()`, `brbe_invalidate()`, `brbe_enable()`, `brbe_disable()`, `brbe_branch_attr_valid()`, and `brbe_read_filtered_entries()`. `struct brbe_regset` holds one raw record's `BRBSRC`, `BRBTGT`, and `BRBINF` values. `struct brbe_hw_attr` describes decoded hardware attributes, although the active code stores the raw `BRBIDR0_EL1` in `arm_pmu->reg_brbidr`.

Register access is abstracted through index-switch helpers for `SYS_BRBSRC_EL1(n)`, `SYS_BRBTGT_EL1(n)`, and `SYS_BRBINF_EL1(n)`. Conversion helpers decode valid state, branch type, privilege, mispredict, transaction flags, and compressed cycle count from `BRBINF`.

## Control Flow
`brbe_probe()` reads `ID_AA64DFR0_EL1` to check BRBE version, then validates `BRBIDR0_EL1` format, cycle-count width, and supported record counts before saving the register in the CPU PMU. `brbe_branch_attr_valid()` rejects unsupported perf branch filters, requires at least one branch type, rejects host-excluding or user-and-kernel-excluding configurations, and stores hardware filter encodings in `event->hw.branch_reg.config` and `event->hw.extra_reg.config`.

`brbe_enable()` invalidates old records, ORs together the hardware branch-filter permissions from all active branch-stack events on the CPU PMU, writes BRBCR state including privilege, cycles, flags, and exception capture, handles VHE `BRBCR_EL12` requirements, and finally writes BRBFCR to unpause recording. `brbe_disable()` pauses BRBE and clears BRBCR. `brbe_read_filtered_entries()` builds an event-specific branch type mask, iterates BRBE banks of up to 32 records, reads each record until invalid, converts it into `perf_branch_entry`, filters by branch type and privilege, and stores the resulting count in `branch_stack->nr`.

## Dependencies
The file depends on Arm64 system register definitions, `linux/perf/arm_pmu.h`, generic perf branch stack ABI, bitmap helpers, `access_ok()`, and VHE/hyp-mode helpers. It is compiled only when `CONFIG_ARM64_BRBE` enables the declarations in `arm_brbe.h`.

## Integration Points
CPU PMU code calls `brbe_probe()` during PMU capability discovery, `brbe_branch_attr_valid()` during event validation, `brbe_enable()` and `brbe_disable()` around PMU operation, and `brbe_read_filtered_entries()` when producing branch stack samples. The code stores per-event hardware filter encodings in existing `hw_perf_event` register fields rather than creating a separate event object.

## Risks
BRBE is shared per CPU, so the hardware configuration is the OR of all active branch-stack events; event-specific filtering is then reapplied in software when samples are read. This can produce half records when privilege permissions differ. Unsupported perf branch filters are intentionally rejected to avoid silent ABI mismatch. Bank selection requires synchronization before record access. Cycle counts with unknown capture are reported as zero, and transaction-state bits only warn because TME is not supported. Incorrect handling of VHE or hyp filters could expose or suppress wrong privilege records.

## Test/Build Signals
Build signals include successful Arm64 compilation with `CONFIG_ARM64_BRBE` and the fallback stubs in `arm_brbe.h` when disabled. Runtime signals include `arm_pmu->reg_brbidr` becoming nonzero on supported hardware, branch-stack events accepting valid filters and rejecting unsupported ones, BRBE registers being paused/unpaused around PMU operation, and perf samples containing correctly typed, privilege-filtered branch entries across one or more banks.
