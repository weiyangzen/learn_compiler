# Research: sources/linux/drivers/soundwire/intel_auxdevice.h

## Purpose
`intel_auxdevice.h` defines the small private interface between Intel controller initialization code and the Intel auxiliary link driver. It exposes startup, wake processing, child-device resume, and the auxiliary-device container type.

## Important APIs and Data Structures
- `intel_link_startup()` starts one SoundWire auxiliary link after the parent audio controller is powered.
- `intel_link_process_wakeen_event()` processes a wake event for one auxiliary link.
- `intel_resume_child_device()` is a callback used with `device_for_each_child()` to resume probed and enumerated slave devices.
- `struct sdw_intel_link_dev` embeds `struct auxiliary_device` and `struct sdw_intel_link_res`.
- `auxiliary_dev_to_sdw_intel_link_dev()` converts an auxiliary device pointer back to the Intel link container.

## Control Flow
`intel_init.c` allocates `struct sdw_intel_link_dev`, populates `link_res`, initializes the embedded auxiliary device, and registers it. `intel_auxdevice.c` receives the auxiliary device in probe/startup/PM paths, uses the container macro to recover `link_res`, and stores the Cadence runtime as auxiliary driver data.

## Dependencies
This header depends on auxiliary bus and device types through including C files, and on `struct sdw_intel_link_res` from `intel.h`. It intentionally contains declarations only and no policy.

## Integration Points
- Included by `intel_init.c` for device registration and wake/startup dispatch.
- Included by `intel_auxdevice.c` for lifecycle implementations.
- The embedded `link_res` is the handoff from parent controller resources to per-link driver state.

## Risks
- The container macro assumes `auxdev` is embedded exactly in `struct sdw_intel_link_dev`; misuse with a different auxiliary device type would corrupt memory.
- This header does not enforce initialization order; callers must ensure `link_res` is populated before `auxiliary_device_add()`.
- Function prototypes expose link operations but no explicit disabled-link return contract.

## Test and Build Signals
Compile success indicates the Intel init and auxiliary driver agree on the container layout. Runtime signal is that `auxiliary_get_drvdata()` returns a Cadence object after auxiliary probe, and startup/wake loops in `intel_init.c` can safely call the declared functions for enabled links.
