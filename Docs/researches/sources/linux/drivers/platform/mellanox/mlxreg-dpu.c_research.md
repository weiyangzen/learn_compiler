# Research: sources/linux/drivers/platform/mellanox/mlxreg-dpu.c

## Purpose
`mlxreg-dpu.c` is a platform driver for NVIDIA DPU management devices. It instantiates the top DPU I2C client, builds a regmap over the DPU register space, validates the DPU type, and registers child platform devices for generic register I/O and hotplug/event handling.

## Important APIs and Data Structures
- The platform driver is named `mlxreg-dpu` and expects `struct mlxreg_core_data` platform data with I2C board information.
- `struct mlxreg_dpu` stores the parent device, platform core data, selected IO and hotplug platform data, and child platform device handles.
- `mlxreg_dpu_regmap_conf` describes a 16-bit register, 8-bit value regmap with explicit readable, writeable, and volatile register callbacks.
- `mlxreg_dpu_io_data[]` describes sysfs-facing registers such as FPGA version/part number, reset controls, reset causes, DPU ID, voltage regulator update status, boot progress, and UFM upgrade.
- `mlxreg_dpu_hotplug_items[]` describes power-good and health-event groups consumed by `mlxreg-hotplug`.
- `mlxreg_dpu_copy_hotplug_data()` deep-copies hotplug platform-data arrays so per-device mutable state is not shared globally.

## Control Flow
- Probe obtains the target I2C adapter from platform data, creates the DPU I2C client, initializes an I2C regmap, syncs the regcache, stores private state, and calls `mlxreg_dpu_config_init()`.
- Config init reads `MLXREG_DPU_REG_CONFIG3_OFFSET` to validate the DPU type. For the BF3 DPU type it copies default hotplug data and selects the default register I/O data.
- The driver registers an `mlxreg-io` child with the regmap so generic sysfs register attributes are created.
- If an IRQ is available from board info, it registers an `mlxreg-hotplug` child with the copied hotplug data and IRQ.
- Remove unregisters hotplug and IO children, unregisters the I2C client, and drops the adapter reference.

## Dependencies
- Uses I2C core, platform data from `<linux/platform_data/mlxreg.h>`, regmap over I2C, and platform child registration.
- Relies on `mlxreg-io` and `mlxreg-hotplug` drivers to expose register attributes and process events.
- The DPU register map and type value must match hardware firmware/CPLD definitions.

## Integration Points
- Typically created by a parent hotplug/platform driver that passes `mlxreg_core_data`.
- Exposes DPU register controls through the `mlxreg-io` hwmon path.
- Exposes power-good and health changes through `mlxreg-hotplug` uevents/hwmon attributes.
- Uses the I2C board-info IRQ as the hotplug interrupt source.

## Risks
- Probe assumes valid platform data and board info; missing data returns `-EINVAL`.
- Hotplug data contains mutable fields such as caches and device attachment state, so failure to deep-copy would create cross-device corruption; this file handles that for hotplug data but IO data remains shared and receives a regmap pointer.
- Failure unwinding must unregister child devices in reverse order; errors in child registration can otherwise leave sysfs devices or I2C clients behind.
- The type switch currently accepts only BF3, so new DPU types require explicit data tables and validation.

## Test and Build Signals
- Build requires I2C, regmap, platform device support, and the Mellanox `mlxreg` platform data definitions.
- Probe success should create an I2C client, sync regmap, register `mlxreg-io`, and optionally register `mlxreg-hotplug`.
- Runtime checks should read DPU version/ID attributes, exercise writable reset/UFM controls where safe, and verify power/health event uevents when the IRQ is wired.
