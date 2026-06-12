# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pow-defs.h

## Purpose
This header defines the CSR map and bitfield layout for the POW hardware scheduler/work-queue block. It exposes the registers needed to manage group masks, QoS thresholds, input queue thresholds, ECC/error reporting, interrupt thresholds, and internal performance counters.

## Important APIs/data structures
- `CVMX_POW_*` macros compute CSR addresses for BIST, ECC, interrupt, group-mask, QoS, no-schedule counters, work-queue interrupt thresholds, and performance counters.
- `union cvmx_pow_ecc_err` exposes single-bit and double-bit ECC status and enables, syndrome bits, remote pointer errors, and IOP-related fault fields, with smaller layouts for early chips.
- `union cvmx_pow_int_ctl` provides the no-broadcast-response threshold and a disable bit.
- `union cvmx_pow_pp_grp_mskx` maps a processing core to an allowed work-group mask and, on richer chips, per-QoS priorities.
- `union cvmx_pow_qos_thrx` defines min/max thresholds and free/buffer/deschedule counters for each QoS level, with multiple model-specific counter widths.
- `union cvmx_pow_qos_rndx` controls randomization state across QoS levels.
- `union cvmx_pow_iq_cntx`, `cvmx_pow_iq_thrx`, `cvmx_pow_iq_int`, and `cvmx_pow_iq_int_en` represent input-queue counts and interrupt controls.
- `union cvmx_pow_wq_int`, `cvmx_pow_wq_int_cntx`, `cvmx_pow_wq_int_pc`, and `cvmx_pow_wq_int_thrx` define work-queue interrupt cause bits, per-group counters, interrupt PCs, and threshold programming.
- `union cvmx_pow_nos_cnt`, `cvmx_pow_nw_tim`, `cvmx_pow_pf_rst_msk`, and the `*_pc*` unions expose scheduler timing and internal event counters.

## Control flow
The header contains no code, but it supports the classic POW control flow:
1. Program per-core group masks and QoS priorities.
2. Set QoS and work-queue interrupt thresholds.
3. Enable IQ/WQ interrupts and error reporting.
4. Poll counters such as `NOS_CNT`, `IQ_CNTX`, and `WQ_INT_CNTX` to understand scheduler pressure.
5. Read ECC/error and performance-counter registers during recovery or debug.

## Dependencies
- Depends on `CVMX_ADD_IO_SEG`, `uint64_t`, and `__BIG_ENDIAN_BITFIELD`.
- Consumed by higher-level POW interfaces such as `cvmx-pow.h` and by PKO code that optionally uses POW atomic-tag locking.
- Includes late-file compatibility overlap with `cvmx_sso_wq_int_thrx`, signaling family evolution toward SSO while preserving POW-compatible layouts.

## Integration points
- Central to ingress scheduling because PIP tag/group decisions ultimately target POW groups and QoS queues defined by these registers.
- Used by PKO locking paths that rely on POW tag switching for exclusion and ordering.
- Consumed by interrupt and scheduler-management code that balances work across cores.

## Risks
- The file contains many generation-specific width changes for counters and thresholds; using the wrong struct can underflow or overflow interpreted values.
- Group masks and QoS thresholds directly affect work visibility and fairness; incorrect programming can starve cores or make work disappear from expected groups.
- ECC and interrupt registers often mix status with enable bits, so sloppy updates can either clear needed diagnostics or flood the system with interrupts.
- Internal counter names are low-level and require contextual knowledge; misreading them can lead to wrong scheduler tuning decisions.

## Test/build signals
- Build signal: declaration-only header that mainly validates the shared Octeon type environment.
- Runtime signal: correct work delivery to expected cores/groups, sensible interrupt counts, and stable ECC status validate the register definitions.
- Debug signal: when packet scheduling or atomic-tag locking misbehaves, the group-mask, threshold, and ECC/interrupt unions in this file are primary evidence sources.
