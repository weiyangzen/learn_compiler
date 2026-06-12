# Research: sources/linux/arch/powerpc/perf/perf_regs.c

## Purpose
This file implements the PowerPC perf register-sampling ABI. It maps perf register IDs to saved `pt_regs` offsets, exposes live PMU extension registers when available, validates register masks, and reports the user ABI width for sampled tasks.

## Important APIs/data structures
- `PERF_REG_EXTENDED_MASK` is a global bitmask set by PMU code such as `power10-pmu.c` to declare which extended PMU registers are available for sampling.
- `pt_regs_offset[]` maps each `PERF_REG_POWERPC_*` base register ID to an offset within `struct pt_regs`.
- `get_ext_regs_value()` reads live PMU-related SPRs such as PMC1-6, MMCR0-3, SIAR, SIER2, SIER3, and SDAR.
- `perf_reg_value()` is the main accessor used by perf to return either saved trap-frame registers or extended PMU registers.
- `perf_reg_validate()`, `perf_reg_abi()`, and `perf_get_regs_user()` provide mask validation and user ABI selection.

## Control flow
- `perf_reg_value()` first special-cases unsupported pseudo-saved slots for `SIER` and `MMCRA` on 32-bit or FSL embedded configurations, returning zero there.
- If the requested ID is in the extended-register range, it delegates to `get_ext_regs_value()` to read the current hardware register.
- Otherwise it bounds-checks against `PERF_REG_EXTENDED_MAX` and retrieves the value from the sampled `pt_regs` image using `regs_get_register()`.
- `perf_reg_validate()` rejects empty masks and masks containing bits outside `PERF_REG_EXTENDED_MASK | PERF_REG_PMU_MASK`.
- `perf_get_regs_user()` records the current task’s trap frame and ABI width for later perf sample emission.

## Dependencies
- Linux perf core, task/stack helpers, and `asm/perf_regs.h`.
- PowerPC ptrace definitions and PMU SPR accessors such as `mfspr()` and `get_pmcs_ext_regs()`.
- CPU/PMU support functions like `is_sier_available()` and `is_tsk_32bit_task()`.

## Integration points
- Later PMU implementations set `PERF_REG_EXTENDED_MASK` to advertise extra register availability. In this subset, `power10-pmu.c` sets it for PMU mask 3.1 support during PMU initialization.
- Perf’s register sampling path relies on these helpers whenever userspace requests `PERF_SAMPLE_REGS_USER` or PMU extended registers.
- The file bridges architectural exception-frame layout and perf’s architecture-neutral register-sampling interfaces.

## Risks
- Extended registers are read live, not from the saved interrupt frame, so consumers must understand they can differ from the precise sampled interrupt point.
- The file reuses `regs->dar` and `regs->dsisr` as storage slots for SIER/MMCRA in some flows; mismatch with interrupt-handler save conventions would corrupt higher-level decoding.
- Availability is controlled by a mutable global mask, so PMU init ordering matters for userspace-visible register support.

## Test/build signals
- Build signals include successful population of `pt_regs_offset[]` against the active `struct pt_regs` layout.
- Runtime signals include accepted register masks via `perf_reg_validate()`, correct ABI values from `perf_reg_abi()`, and nonzero extended register reads when a PMU has enabled them.
- Warnings arise when userspace requests an out-of-range register ID, due to `WARN_ON_ONCE(idx >= PERF_REG_EXTENDED_MAX)`.
