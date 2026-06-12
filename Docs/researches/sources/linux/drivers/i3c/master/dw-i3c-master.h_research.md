# Research: sources/linux/drivers/i3c/master/dw-i3c-master.h

## Purpose
This header defines the shared state and platform hook interface for the DesignWare I3C master driver and its platform-specific wrappers.

## Important APIs/Data Structures
- `DW_I3C_MAX_DEVS` limits cached DAT entries to 32.
- `struct dw_i3c_master_caps` records command and data FIFO depths.
- `struct dw_i3c_dat_entry` caches a device address, whether it is an I2C address, and the IBI-enabled I3C descriptor.
- `struct dw_i3c_master` embeds `i3c_master_controller` and stores hardware resources, queue state, capabilities, timing snapshots, quirks, DAT cache, lock, platform ops, and hotjoin work.
- `struct dw_i3c_platform_ops` lets wrappers hook early init and DAT IBI programming.
- `dw_i3c_common_probe()` and `dw_i3c_common_remove()` are the shared lifecycle functions.

## Control Flow
The header has no executable top-level flow. Platform drivers fill or embed `struct dw_i3c_master`, optionally set `platform_ops`, and call `dw_i3c_common_probe()`. During common bus init and IBI enable/disable, the implementation calls `platform_ops->init()` and `platform_ops->set_dat_ibi()`.

## Dependencies
- Linux clock, I3C master, reset, and type headers.
- Implemented by `dw-i3c-master.c` and consumed by platform wrappers such as `ast2600-i3c-master.c`.

## Integration Points
- Defines the ownership boundary between common DesignWare logic and SoC-specific code.
- The DAT entry cache is shared with IRQ-time IBI lookup, so the header documents locking expectations for `devs_lock`.

## Risks
- Wrappers must not sleep in `set_dat_ibi()` because it is called with the DAT lock held.
- Changes to `struct dw_i3c_master` affect both the base driver and wrappers.
- `DW_I3C_MAX_DEVS` must remain compatible with hardware-reported DAT depth assumptions.

## Test/Build Signals
- Build both the base DesignWare driver and AST2600 wrapper to validate the shared interface.
- Exercise IBI enable/disable on a wrapper to cover `set_dat_ibi()`.
- Run suspend/resume and hotjoin tests to cover state fields declared here.
