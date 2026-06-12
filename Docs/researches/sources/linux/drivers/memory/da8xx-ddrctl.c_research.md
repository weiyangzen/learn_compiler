# Research: sources/linux/drivers/memory/da8xx-ddrctl.c

## Purpose
This small TI DA8xx DDR2/mDDR controller driver applies hardcoded board-specific DDR controller tuning values. It exists because the affected settings are performance/configuration knobs without a suitable Linux framework, and they are not intended as generic device-tree policy.

## Important APIs/Data Structures
`struct da8xx_ddrctl_config_knob` describes a named register field with offset, mask, and shift. `struct da8xx_ddrctl_setting` gives a named value. `struct da8xx_ddrctl_board_settings` maps a machine compatible string to a null-terminated settings list. The only current knob is `da850-pbbpr` at offset `0x20`; the only board configuration is `ti,da850-lcdk` with value `0x20`.

## Control Flow
Probe first calls `da8xx_ddrctl_get_board_settings()`, which scans `da8xx_ddrctl_board_confs` with `of_machine_is_compatible()`. If the board is unknown, probing fails with `-EINVAL`. It maps resource 0, then walks each setting, finds the matching knob, validates that the register fits within the mapped resource, reads the register, applies the mask and shifted value, and writes the result.

## Dependencies
The driver depends on OF machine compatibility, platform MMIO resources, and standard readl/writel access. It uses no runtime PM, IRQs, child device population, or exported APIs.

## Integration Points
It binds to the controller compatible `ti,da850-ddr-controller`, but actual behavior is gated by the root machine compatible. The register programming is a one-shot probe-time side effect for boards listed in the local table.

## Risks
The mask semantics preserve only bits included by `mask`, so adding knobs requires careful review of field polarity and neighboring bits. Unknown boards fail probe rather than no-oping, which may be noisy if the compatible is present without a matching board entry. Register bounds checking prevents overrun but silently skips invalid future knob offsets.

## Test/Build Signals
Build signals are normal module compilation and OF match table generation. Runtime signals are probe success on `ti,da850-lcdk`, debug output for written values when dynamic debug is enabled, and unchanged behavior on unsupported boards due to explicit `-EINVAL`.
