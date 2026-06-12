# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/dp/dp_comm.h

## Purpose

This header defines shared Hibmc DisplayPort data structures, register-field helpers, constants, and cross-file function prototypes used by the DP AUX, link training, hardware, and serdes implementation files.

## Important APIs/Data Structures

- `HIBMC_DP_LANE_NUM_MAX` caps the driver-supported DP lane count at two.
- `struct hibmc_link_status` records clock recovery and channel equalization status.
- `struct hibmc_link_cap` stores negotiated link rate and lane count.
- `struct hibmc_dp_link` combines link status, per-lane training set, and link capabilities.
- `struct hibmc_dp_dev` holds the DP AUX pointer, DRM device pointer, MMIO base, register lock, link state, DPCD buffer, downstream port info, DP descriptor, branch-device flag, HPD status, and serdes MMIO base.
- `dp_field_modify()` and `hibmc_dp_reg_write_field()` implement masked read-modify-write register updates with locking.
- Function prototypes expose AUX initialization, link training, serdes initialization, serdes rate switch, and serdes TX configuration.

## Control Flow

The header provides macro-level control flow for register updates. `hibmc_dp_reg_write_field()` captures the device pointer, calculates an MMIO address, locks `dp->lock`, reads the register, modifies the requested field through `FIELD_PREP()`, writes the result, and unlocks. Other runtime control flow is implemented in the corresponding `.c` files.

## Dependencies

The header depends on Linux types, bitops, errno, mutex, kernel, bitfield, MMIO helpers, and DRM DP helper definitions. It includes `dp_hw.h` for `struct hibmc_dp` and related hardware declarations used by prototypes.

## Integration Points

- `dp_aux.c` uses `struct hibmc_dp_dev` and `hibmc_dp_reg_write_field()` for AUX setup and reset.
- DP link and serdes source files use the shared link state, DPCD buffers, lane constants, and prototypes.
- Higher-level Hibmc DP integration owns or passes `struct hibmc_dp` and `struct hibmc_dp_dev` through these interfaces.

## Risks

- The register write macro declares a local `u32 reg_value` inside a macro block; callers must use it as a statement and avoid surprising scope expectations.
- All field writes serialize on `dp->lock`; direct read/write paths outside the macro can race unless they coordinate separately.
- The two-lane maximum is hard-coded into array sizes and serdes/link prototypes; supporting four lanes requires structural changes.
- Shared structs expose mutable link and HPD state without per-field locking documentation beyond the register lock.

## Test/Build Signals

- Build signal: all Hibmc DP objects compile against shared structs and prototypes.
- Runtime signal: AUX initialization, link training, and serdes configuration can share `hibmc_dp_dev` state without lockdep issues or invalid register field writes.
