# Research: sources/linux/drivers/dma/qcom/hidma_mgmt.c

## Purpose
This file drives the Qualcomm HIDMA management block. It programs controller-wide QoS and transaction policy registers, exposes tunable module parameters that can override firmware properties, initializes runtime PM, and creates the sysfs management surface through the companion sysfs file.

## Important APIs/Data Structures
- `struct hidma_mgmt_dev` from `hidma_mgmt.h` carries hardware version, transaction/burst limits, per-channel priority and weight arrays, MMIO base, and platform device linkage.
- `hidma_mgmt_setup()` is the key programming API: it validates limits and writes max request size, max outstanding transactions, per-channel priority/weight, and reset timeout into management registers.
- `hidma_mgmt_probe()` is the main platform entry point that maps resources, reads device properties, allocates per-channel arrays, calls setup, enables the hardware, and initializes sysfs.
- Module parameters `max_write_request`, `max_read_request`, `max_wr_xactions`, and `max_rd_xactions` can override ACPI/firmware-supplied defaults.

## Control Flow
- `hidma_mgmt_probe()` enables runtime PM, maps the management register block, reads `dma-channels`, `channel-reset-timeout-cycles`, burst limits, and transaction limits from firmware properties, applies module-parameter overrides, allocates `priority` and `weight` arrays, and calls `hidma_mgmt_setup()`.
- `hidma_mgmt_setup()` validates power-of-two burst sizes and transaction range bounds, normalizes zero weights to one, writes max request and outstanding transaction registers, reads hardware version, programs each channel's priority/weighted-round-robin field, updates reset timeout, and drops PM usage.
- Probe then sets the enable bit in `HIDMA_CFG_OFFSET`, calls `hidma_mgmt_init_sys()` to build sysfs controls, publishes driver data, and leaves the block autosuspend-enabled.

## Dependencies
- Depends on `hidma_mgmt.h` for the device structure and exported setup/sysfs init declarations.
- Uses ACPI matching, generic firmware property reads, runtime PM, MMIO access, and module parameters.
- Pairs with `hidma_mgmt_sys.c` for sysfs creation and runtime retuning.

## Integration Points
- Acts as the policy/configuration companion to the data-path HIDMA channel driver in `hidma.c`.
- Exports `hidma_mgmt_setup()` so sysfs writes from `hidma_mgmt_sys.c` can reapply the whole hardware policy after each change.
- The hardware version and channel count reported here shape the user-visible management interface.

## Risks
- Reprogramming is whole-device scoped; a bad sysfs or module-parameter value affects every HIDMA channel on the controller.
- Validation is strict and will fail probe if required properties are missing or out of range.
- The code assumes weights and priorities arrays are fully allocated to `dma_channels`; mismatched firmware channel counts can break management setup early.
- Runtime PM wraps register writes but probe does not include a dedicated remove path, so teardown is largely implicit through device-managed resources and PM disable on probe failure.

## Test/Build Signals
- Build signal: compiled as `module_platform_driver(hidma_mgmt_driver)` and matched through the `QCOM8060` ACPI ID.
- Runtime signal: successful probe requires the management MMIO resource, one IRQ resource, and the full set of expected firmware properties.
- Observable success is logged as hardware revision plus channel count, and further surfaced through sysfs controls created by the companion sysfs file.

