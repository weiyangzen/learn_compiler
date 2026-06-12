# Research: sources/linux/drivers/gpu/drm/i915/gvt/edid.c

## Purpose
`edid.c` emulates EDID access for Intel GVT vGPUs through the guest-visible GMBUS MMIO interface and through DisplayPort I2C-over-AUX writes. It lets a guest graphics driver probe monitor data without directly touching host display hardware, using the per-port EDID blocks stored in `vgpu->display.ports`.

## Important APIs and Data Structures
The exported entry points are `intel_gvt_i2c_handle_gmbus_read()`, `intel_gvt_i2c_handle_gmbus_write()`, `intel_gvt_i2c_handle_aux_ch_write()`, and `intel_vgpu_init_i2c_edid()`. Internally, `edid_get_byte()` advances `struct intel_vgpu_i2c_edid.current_edid_read` and returns a byte from `struct intel_vgpu_edid_data.edid_block`. The implementation uses `struct intel_vgpu_i2c_edid` fields for bus state, selected port, EDID target selection, availability, GMBUS phase, and AUX message state.

## Control Flow
GMBUS handling starts when the guest writes `PCH_GMBUS0`; the write resets I2C/EDID state, maps the selected GMBUS pin to a GVT display port with platform-specific helpers, and marks EDID available only for an attached non-DP monitor. A `PCH_GMBUS1` write decodes target address, index, byte count, and bus cycle, updates `GMBUS_ACTIVE` and phase state, and accepts only the EDID I2C address. `PCH_GMBUS3` reads consume up to four EDID bytes per register read and move to idle or wait phase at the end of a transfer.

For AUX, writes to data registers are cached in vGPU virtual MMIO. A control write with `DP_AUX_CH_CTL_SEND_BUSY` decodes the AUX message, recognizes I2C-over-AUX start/restart/stop/read operations, selects EDID address `0x50`, returns ACKs, and supplies one EDID byte in the AUX data register for reads.

## Dependencies
This file depends on GVT state from `gvt.h`, display port helpers such as `intel_vgpu_has_monitor_on_port()` and `intel_vgpu_port_is_dp()`, virtual MMIO macros `vgpu_vreg()` and `vgpu_vreg_t()`, and i915 display register definitions for GMBUS and AUX. It also uses platform checks such as `IS_BROXTON()`, `IS_COFFEELAKE()`, and `IS_COMETLAKE()` to interpret GMBUS pin selections.

## Integration Points
The MMIO layer routes GMBUS register accesses into the exported read/write handlers. DisplayPort AUX emulation calls `intel_gvt_i2c_handle_aux_ch_write()` with a port index. The EDID source data is owned by the vGPU display model, and hotplug/display setup code is expected to populate the port EDID pointers before the guest probes them.

## Risks
The emulation intentionally supports only EDID-style transactions and logs or ignores unsupported target addresses and write operations. The byte accounting in `gmbus3_mmio_read()` mixes total byte count and EDID offset, so unusual indexed reads could expose edge cases. AUX support assumes simple I2C-over-AUX EDID reads and does not emulate the full AUX protocol. Wrong platform pin-to-port mapping would make an otherwise valid monitor look absent.

## Test and Build Signals
Build coverage comes from compiling the i915 GVT code with the GMBUS/AUX register definitions available. Runtime signals include guest monitor detection, EDID reads over both HDMI-style GMBUS and DP AUX, absence of `gvt_vgpu_err()` messages such as improper read sequence or EDID-size overflow, and expected `GMBUS_SATOER` behavior when no usable monitor is attached.
