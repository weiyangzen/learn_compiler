# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_6_regs.h

## Purpose
This file is the auto-generated register definition header for `NIF_RTR_CTRL_6`, the seventh listed instance of Gaudi's `RTR_CTRL` block. It serves as the symbolic address map for the instance-6 router controller, letting the driver target the correct MMIO region for configuration, protection setup, routing policy, and telemetry.

## Important APIs and Data Structures
The header offers no procedural API and no C data structures. Its exported surface is the `mmNIF_RTR_CTRL_6_*` macro set. Major families are:

- `PERM_SEL` for top-level mode/selection.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*` arrays for polynomial-based HBM and SRAM behavior.
- `SCRAM_*` and `RL_*` controls for scrambling and per-path rate limiting, with enable, reset, timeout, saturation, and reduction knobs.
- `E2E_*` controls for end-to-end HBM/PCI handling and detailed AR/AW counter programming, including per-channel wrap/count registers for all four HBM groups.
- `NON_LIN_EN` and `NL_*` registers for non-linear memory/bank selection and offset tables.
- `RANGE_SEC_*` and `RANGE_PRIV_*` registers implementing 16-entry AW and AR address filters with hit tracking.
- `RGL_*` configuration, expected-latency, token, bank-ID, shift, and watchdog registers.

The defined address space runs from `0x3E6108` through `0x3E6CBC`.

## Control Flow
The header is declarative only. The implied consumer flow is:

1. Use this register namespace when initializing or servicing router-control instance 6.
2. Program static tables for routing, scrambling, non-linear translation, and protection windows.
3. Enable runtime features and clear/reset subsystems where necessary.
4. Tune timeouts, wraps, token budgets, and expected-latency parameters.
5. Inspect counters and status signals to confirm behavior or troubleshoot faults.

Any stricter ordering, polling, or locking requirements must come from surrounding driver logic or hardware manuals, not from this file.

## Dependencies
- Include guard `ASIC_REG_NIF_RTR_CTRL_6_REGS_H_`.
- Standard macro preprocessing.
- Auto-generation workflow for ASIC register headers.

The header does not reference external types or helpers directly. Effective use requires other code to perform MMIO accesses and define field-level values.

## Integration Points
- Driver code for the `NIF_RTR_CTRL_6` block can use these symbols as its canonical register addresses.
- Common `RTR_CTRL` programming routines can target this block by binding to the `_6` prefix and the `0x3E6xxx` address window.
- Security, privilege, and address-remapping flows can populate the `RANGE_*` and `NL_*` tables here.
- Runtime diagnostics can sample E2E counters, rate-limiter saturation flags, range-hit outputs, and the RGL watchdog to validate hardware behavior.

## Risks
- The register map is broad but semantically thin; names alone may not be sufficient to avoid incorrect field programming.
- Repeated indexed tables make copy/paste and iteration bugs likely in users of the header.
- Instance confusion is a concrete risk because sibling headers expose the same shape at different base addresses.
- Security and privilege controls increase the impact of programming mistakes.
- Auto-generated provenance means source-of-truth fixes should happen upstream, not in the generated header.

## Test and Build Signals
- Build signal: this header is unlikely to break compilation because it is macro-only and self-guarded.
- Build signal: the `_6` prefix keeps instance names distinct.
- Test signal: integration tests can verify correct hardware targeting by observing accesses and responses in the `0x3E6108` to `0x3E6CBC` region.
- Test signal: the presence of counter and status registers such as `E2E_*_CTR_CNT`, `RANGE_*_HIT_*`, `RL_*_SAT`, and `RGL_WDT` provides direct hardware observability for bring-up and regression checks.
