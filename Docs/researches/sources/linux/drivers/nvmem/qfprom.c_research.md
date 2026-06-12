# Research: sources/linux/drivers/nvmem/qfprom.c

## Purpose
Implements Qualcomm QFPROM corrected/raw eFuse NVMEM access, including optional permanent fuse blowing for SoCs with full resource and power data.

## Important APIs/data structures
`struct qfprom_priv` stores corrected, raw, config, and security regions plus clock/regulator state. `qfprom_reg_read()` reads corrected or raw data based on module parameter. `qfprom_reg_write()` sequences fuse blowing. Keepout arrays block unsafe SoC-specific regions.

## Control flow
Probe always maps corrected space and registers read support. If raw/config/security resources exist, it detects QFPROM version, gets regulator and optional core clock, and enables writes only for known version data. Writes validate word alignment, enable clock/regulator/power domain, program timer and accel registers, poll ready, write raw words, poll finish, then restore all touched state.

## Dependencies
Uses MMIO, clk, regulator, runtime PM, generic PM domain performance state, iopoll, NVMEM keepouts, module parameters, and OF match data.

## Integration points
Matches generic `qcom,qfprom` and SC7180/SC7280 variants with keepouts. NVMEM cell fixup aligns cell reads to 32-bit boundaries while preserving bit offsets.

## Risks
Fuse writes are irreversible and only safe with correct SoC timing/voltage data. Read raw mode bypasses corrected view. Missing write resources silently leaves provider read-only. Failure during enable/disable must restore shared regulator and clock state.

## Test/build signals
Build exposes module parameter `read_raw_data`. Runtime logs include alignment errors, enable failures, initial/finish ready timeouts, and NVMEM registration failures.
