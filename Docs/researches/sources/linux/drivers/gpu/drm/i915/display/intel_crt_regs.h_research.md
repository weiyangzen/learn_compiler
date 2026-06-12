# Research: sources/linux/drivers/gpu/drm/i915/display/intel_crt_regs.h

## Purpose
`intel_crt_regs.h` defines ADPA register addresses and bitfields for analog VGA/CRT output control and hotplug detection.

## Important APIs/Data Structures
- Register addresses: `ADPA`, `PCH_ADPA`, and `VLV_ADPA`.
- Output control bits include `ADPA_DAC_ENABLE`, pipe select masks/prep macros for legacy and CPT/PCH variants, sync polarity bits, and sync disable bits.
- Hotplug fields include monitor status mask/values, enable, period, warmup, sample, voltage, voltage reference, and force-trigger bits.
- Uses `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP` field helpers.

## Control Flow
- No runtime flow; CRT code reads/writes these fields to configure DPMS, pipe routing, sync polarity, reset hotplug mode, and detect monitor status.
- `ADPA_CRT_HOTPLUG_FORCE_TRIGGER` is set by detection paths and polled until hardware clears it.

## Dependencies
- Includes `intel_display_reg_defs.h` for MMIO and bitfield macros.
- Depends on `VLV_DISPLAY_BASE` and pipe enum values supplied through display register infrastructure.

## Integration Points
- Used directly by `intel_crt.c`.
- ADPA status also supports hardware state readback and assert paths through `intel_crt_port_enabled()`.

## Risks
- Pipe select masks differ between CPT and non-CPT hardware; using the wrong mask misroutes analog output.
- Hotplug monitor bits are status bits but share the register with control bits, so writes must mask carefully.
- Force-trigger sequences can affect HPD behavior and require timeout handling.

## Test/Build Signals
- Compile coverage catches missing register helper definitions.
- Runtime validation should verify ADPA programming for enable/disable, pipe selection, sync polarity, and hotplug status on supported hardware.
