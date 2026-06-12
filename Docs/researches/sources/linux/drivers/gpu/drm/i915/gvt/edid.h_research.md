# Research: sources/linux/drivers/gpu/drm/i915/gvt/edid.h

## Purpose
`edid.h` defines the EDID and I2C emulation contract used by Intel GVT display virtualization. It provides constants, state structures, and public function prototypes for GMBUS and DisplayPort AUX EDID handling.

## Important APIs and Data Structures
`EDID_SIZE` fixes the emulated block length at 128 bytes, and `EDID_ADDR` defines the accepted I2C target address as `0x50`. `struct intel_vgpu_edid_data` stores a validity flag plus the EDID byte block. `struct intel_vgpu_i2c_edid` is the central state container: it records whether the active sequence is GMBUS or AUX, the selected port, target selection, availability, current byte index, and nested GMBUS/AUX state.

The important enums are `enum gmbus_cycle_type`, `enum gvt_gmbus_phase`, and `enum i2c_state`. Public functions initialize state and handle GMBUS reads, GMBUS writes, and AUX channel writes.

## Control Flow
The header models one non-interleaved EDID transaction at a time. Callers initialize `struct intel_vgpu_i2c_edid`, then a GMBUS or AUX handler transitions `state` to `I2C_GMBUS` or `I2C_AUX_CH`, marks the EDID target selected when address `0x50` is seen, and advances `current_edid_read` as data is returned.

## Dependencies
The header only directly includes Linux types and forward declares `struct intel_vgpu`. Its structures are embedded by `struct intel_vgpu_display` in `gvt.h` and implemented by `edid.c`.

## Integration Points
`gvt.h` includes this header and stores `struct intel_vgpu_i2c_edid` in each vGPU display object. MMIO emulation code can call the declared GMBUS handlers, and AUX emulation paths can call the declared AUX write handler.

## Risks
The state model assumes GMBUS and AUX EDID sequences do not interleave. Any future caller that tries to emulate parallel transactions would need extra locking or per-bus state. The fixed 128-byte EDID block excludes extension blocks unless higher-level code layers them separately.

## Test and Build Signals
The main build signal is that GVT display and MMIO code compile against these declarations. Runtime validation should confirm EDID reads reset state correctly, reject non-EDID targets gracefully, and keep `current_edid_read` inside `EDID_SIZE`.
