# Research: sources/linux/drivers/crypto/intel/qat/qat_6xxx/adf_drv.c

## Purpose
This file is the PCI probe path for the 6xxx PF driver. It is more devm-oriented than the older drivers: it registers cleanup actions, seeds a default `ServicesEnabled` configuration based on SKU and device ID parity, maps the three BARs, and starts the device through the common runtime.

## Important APIs/Data Structures
Key structures are `adf_accel_dev`, `adf_hw_device_data`, and the local `bar_map[]`. Important APIs include `adf_init_hw_data_6xxx()`, `adf_gen6_cfg_dev_init()`, `devm_add_action_or_reset()`, `adf_cfg_dev_add()`, `adf_dbgfs_init()`, and `adf_dev_up()`.

## Control Flow
Probe validates NUMA, allocates the device structures, reads several fuse registers, enables the PCI function, registers the device with the manager, initializes 6xxx hw-data, derives masks and SKU, creates config storage, selects a default service profile, computes capabilities, maps BARs, saves PCI state, installs debugfs cleanup, and runs `adf_dev_up(accel_dev, true)`. Shutdown only calls `adf_dev_down()`; most teardown is handled by devm actions.

## Dependencies
It depends on the common QAT core plus gen6-specific hw-data, shared heartbeat support, and the common config/debugfs/device-manager layers.

## Integration Points
This file is where the 6xxx family’s initial service personality is chosen before firmware capability reporting and RL/ring setup in the hw-data layer. It also connects the family to common AER and SR-IOV support.

## Risks
The main risks are policy encoded in probe, especially the default service heuristic and the action-registration order. If those drift from hw-data expectations, startup or teardown can break in ways that are harder to see than the older explicit remove paths.

## Test/Build Signals
Signals are successful devm-managed probe, `adf_dev_up()` success, and explicit device errors from capability or BAR setup. There are no embedded tests.
