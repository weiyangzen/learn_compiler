# Research: sources/linux/arch/powerpc/platforms/powernv/ultravisor.c

## Purpose
This file detects the Ultravisor firmware environment on PowerNV and exposes the Ultravisor memory console (`memcons`) log through sysfs.

## Important APIs/Data Structures
- `early_init_dt_scan_ultravisor()` is the early flattened-DT probe that sets `FW_FEATURE_ULTRAVISOR`.
- `uv_init()` is the later machine init hook that binds the runtime sysfs interface.
- `uv_msglog_read()` backs the `msglog` binary sysfs attribute.
- `uv_msglog_attr` describes the exported `msglog` file under `firmware_kobj/ultravisor`.

## Control Flow
During very early device-tree scanning, `early_init_dt_scan_ultravisor()` checks whether a node is compatible with `ibm,ultravisor`. If so, it sets the PowerPC firmware feature bit and returns success so the platform knows Ultravisor support exists.

Later, `uv_init()` runs as a PowerNV machine subsystem initcall. It exits quickly if the firmware feature bit is not set. Otherwise it locates an `ibm,uv-firmware` node, initializes a `memcons` instance from its `memcons` property, computes the log size, creates a `ultravisor` kobject under `firmware_kobj`, and installs a read-only binary sysfs file named `msglog`.

## Dependencies
- Flattened DT scanning and runtime OF lookup helpers.
- The Ultravisor and firmware feature definitions in `<asm/ultravisor.h>` and `<asm/firmware.h>`.
- The `memcons_*` helpers for firmware log access.

## Integration Points
- Extends the PowerNV firmware feature set at early boot.
- Publishes Ultravisor logs under sysfs for userspace inspection.
- Uses `machine_subsys_initcall(powernv, uv_init)` so the feature appears only on the relevant platform.

## Risks
- If the feature bit is set but the `ibm,uv-firmware` node or `memcons` property is absent, initialization fails late with no retry path.
- The file creates sysfs state but does not implement teardown because the path is intended for boot-time platform lifetime.

## Test/Build Signals
- Presence depends on the DT-compatible node `ibm,ultravisor`.
- The runtime artifact is the sysfs file `.../firmware/ultravisor/msglog`.
- Build success requires the Ultravisor support headers and `memcons` support to be available in the architecture tree.
