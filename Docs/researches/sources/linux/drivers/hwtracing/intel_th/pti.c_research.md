# Research: sources/linux/drivers/hwtracing/intel_th/pti.c

## Purpose
`pti.c` implements Intel TH PTI and LPP output drivers. It exposes output width and clock configuration, programs the PTI control register, and wraps GTH trace enable/disable around PTI/LPP activation.

## Important APIs/data structures
- `struct pti_device` stores MMIO base, owning TH device, PTI mode, free-running clock flag, clock divider, pattern generator, and LPP destination state.
- `pti_mode[]` maps supported PTI widths to control-register mode values.
- Sysfs attributes include `mode`, `freerunning_clock`, `clock_divider`, and LPP-only `lpp_dest`.
- Two `struct intel_th_driver` instances register names `pti` and `lpp`.

## Control flow
Probe maps the PTI/GTH register window, allocates device state, reads current hardware configuration, and stores defaults. Activation builds `REG_PTI_CTL` from mode/clock/pattern/LPP fields, writes it, then calls `intel_th_trace_enable()`. Deactivation disables GTH routing and clears PTI control. Module init registers the PTI driver first, then LPP, and unwinds if LPP registration fails.

## Dependencies
It depends on Intel TH core helpers, MMIO accessors, sysfs parsing, and local `pti.h` register definitions.

## Integration points
GTH assigns PTI or LPP output ports based on output type discovered from GTH hardware. Users configure PTI/LPP attributes under the output device before toggling the generic `active` attribute.

## Risks
`clock_divider_store()` accepts powers of two but stores the raw value in `clkdiv`, while `clock_divider_show()` reports `1u << clkdiv`; this deserves scrutiny because register fields usually encode exponents. LPP destination choices are limited by hardware-present bits read at probe.

## Test/build signals
Build should register both `pti` and `lpp` Intel TH drivers. Runtime tests should verify sysfs validation for widths and dividers, correct LPP destination display, and PTI control register changes around `active` transitions.
