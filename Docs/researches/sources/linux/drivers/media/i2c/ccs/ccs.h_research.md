# Research: sources/linux/drivers/media/i2c/ccs/ccs.h

## Purpose

`ccs.h` is the central private header for the CCS sensor driver. It aggregates internal subsystem headers, defines shared constants and helper macros, and declares the core driver data structures used by `ccs-core.c`, register access, static-data handling, limits, and quirks.

## Important APIs/Data Structures

- Version/profile constants cover SMIA, SMIA++, reset timing, default I2C addresses, default compressed data type, and driver names.
- `CCS_LIM(sensor, limit)` and `CCS_LIM_AT(sensor, limit, offset)` wrap logical limit access through `ccs_get_limit()`.
- `struct ccs_flash_strobe_parms` stores flash strobe configuration.
- `struct ccs_hwconfig` stores parsed hardware configuration: default/alternate I2C address, external clock, CSI lanes/signalling, link frequencies, and optional strobe setup.
- `struct ccs_module_ident` and `struct ccs_module_info` describe known modules and runtime identification data.
- `CCS_IDENT*` macros construct known-module table entries with optional quirk pointers and revision matching flags.
- `struct ccs_csi_data_format` maps media bus code, width, compressed width, and pixel order.
- `struct ccs_subdev` wraps a V4L2 subdevice, pads, pad indexes, control handler, and backpointer to `ccs_sensor`.
- `struct ccs_sensor` is the main driver state object.
- `to_ccs_subdev()` and `to_ccs_sensor()` convert V4L2 subdevice pointers to internal objects.
- Declarations expose `ccs_replace_limit()` and `ccs_get_limit()`.

## Control Flow

This header has no executable flow, but its macros shape runtime behavior. `CCS_LIM()` calls are used throughout the driver to gate feature support, control ranges, PLL limits, image geometry, and stream programming. `to_ccs_sensor()` is used by V4L2 callbacks to recover driver state.

## Dependencies

- Includes Linux mutex and regmap APIs.
- Includes V4L2 controls and subdevice APIs.
- Includes internal CCS headers for static data, limits, quirks, registers, and register access.
- Includes the sibling PLL API and SMIA register definitions.

## Integration Points

- Every C file in this CCS subset either includes `ccs.h` directly or is tied to structures declared here.
- `ccs-core.c` allocates and initializes `struct ccs_sensor`, its `struct ccs_subdev` array, controls, limits, and hardware resources.
- `ccs-reg-access.c` uses `struct ccs_sensor` for regmap, static-data containers, and quirk state.
- `ccs-quirk.c` mutates `struct ccs_sensor` limits and PLL fields through this shared interface.
- `ccs-data.h` data containers are embedded directly in `struct ccs_sensor`.

## Risks

- `struct ccs_sensor` is broad and shared across many paths; field lifetime and locking discipline are critical.
- The mutex comment excludes V4L2 controls at the end of the struct, but many control callbacks still interact with shared state through the same object.
- `CCS_SUBDEVS` is fixed at three and must match source, optional scaler, binner, and pixel-array topology decisions in `ccs-core.c`.
- Limit helper macros hide runtime function calls and offset validation, so incorrect limit IDs or offsets generally fail by returning zero after warnings.
- Hardware configuration fields such as `op_sys_clock` and `strobe_setup` are pointers with ownership outside this header; callers must manage lifetime.

## Test/Build Signals

- Build signal is successful compilation of all CCS files sharing this header and the included PLL/SMIA definitions.
- Runtime signal is that V4L2 callbacks can consistently map subdevices back to the owning sensor, and all `CCS_LIM()` consumers see initialized `sensor->ccs_limits`.
- Locking and lifetime tests should stress probe failure, remove, runtime suspend/resume, control changes, and stream transitions.
