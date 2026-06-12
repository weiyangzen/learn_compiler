# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dvo.c

## Purpose
`intel_dvo.c` implements legacy DVO encoder/connector support for external TMDS/LVDS bridge chips such as sil164, ch7xxx, ivch, tfp410, ch7017, and ns2501.

## Important APIs/data structures
The file exports `intel_dvo_init()` under the I915 build. Internal `struct intel_dvo` embeds `struct intel_encoder`, owns an `intel_dvo_device`, and points to the attached connector. `intel_dvo_devices[]` is the probe table of supported chips, ports, I2C addresses, optional GPIO pins, and device ops.

## Control flow
Initialization allocates encoder and connector objects, assigns encoder callbacks, probes known DVO devices over GMBUS/I2C, initializes the DRM encoder/connector, attaches helper functions, and initializes panel state for LVDS devices. Probing chooses a GMBUS pin, forces bit-banging for transmitter detection, temporarily enables DVO 2x clock on all pipes for ns2501-like requirements, calls the device-specific `init()`, restores DPLL state, and releases bit-bang mode. Enable performs device `mode_set()`, sets `DVO_ENABLE`, and powers the chip through `dpms(true)`; disable powers down and clears the enable bit.

## Dependencies
The file depends on Linux I2C, DRM atomic/helper/EDID/probe APIs, display register access, connector/display utilities, GMBUS, panel helpers, DVO device ops, and DVO register definitions.

## Integration points
Device-specific bridge drivers implement `intel_dvo_dev_ops`. The encoder participates in normal i915 atomic callbacks, connector detection, mode validation, EDID/DDC mode enumeration, and fixed-panel handling.

## Risks
DVO support is highly hardware-specific and legacy. Probe temporarily mutates DPLL registers and depends on restoring them correctly. Mode validation delegates many constraints to device ops and contains an explicit clock-range TODO. Connector DDC uses DPC while chip probing may use other pins.

## Test/build signals
Runtime signals include successful chip detection logs, working EDID or fixed-panel modes, correct enable/disable sequencing, and no DPLL state regressions after failed probes. Build signals include availability of external bridge ops symbols.
