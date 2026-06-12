# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dvo_dev.h

## Purpose
`intel_dvo_dev.h` defines the device-driver interface for legacy external DVO bridge chips used by `intel_dvo.c`.

## Important APIs/data structures
`struct intel_dvo_device` describes a bridge: name, chip type, DVO port, GMBUS GPIO, I2C target address, operation table, private data, and I2C adapter. `struct intel_dvo_dev_ops` defines callbacks for `init`, `dpms`, `mode_valid`, `mode_set`, `detect`, `get_hw_state`, optional `destroy`, and optional `dump_regs`. The header declares external ops tables for supported bridge families.

## Control flow
`intel_dvo.c` copies a table entry into its live device, supplies an I2C bus to `init()`, then delegates mode validation, programming, detection, power, hardware-state readout, and destruction through the ops table.

## Dependencies
The header includes `i915_reg_defs.h` and `intel_display_limits.h`, and forward-declares DRM mode/status and I2C types.

## Integration points
Bridge-specific drivers implement the extern ops. The DVO core treats all devices uniformly through this interface while still carrying chip-specific private data.

## Risks
The `init()` comment says it returns NULL when absent, but the type is bool; users rely on bool semantics. Ops callbacks are mandatory for most runtime behavior, so incomplete device drivers can crash or mis-detect outputs.

## Test/build signals
Build coverage should resolve all extern ops symbols. Runtime signals include successful per-chip probe, mode validation, DPMS, and detect behavior on supported DVO bridge hardware.
