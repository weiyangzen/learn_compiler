# Research: sources/linux/drivers/bus/qcom-ebi2.c

## Purpose

This file implements the Qualcomm EBI2 external memory bus setup driver. It programs chip-select enable bits and per-chip-select XMEM timing registers from DT properties, disables power-save mode in the XMEM block, and then populates child devices that live behind the configured chip selects.

## Important APIs/Data Structures

- `struct cs_data` maps each logical chip select to its enable mask and slow/fast timing register offsets.
- `struct ebi2_xmem_prop` describes each supported DT timing property, whether it belongs in the slow or fast config register, and its bit position plus maximum value.
- `qcom_ebi2_setup_chipselect()` translates one child node’s DT properties into hardware enable/timing register writes.
- `qcom_ebi2_probe()` manages clocks, register mapping, initial reset of chip-select enables, child-node iteration, and child platform population.

## Control Flow

- Probe acquires and enables the `ebi2x` and `ebi2` clocks, maps the base and XMEM register banks, writes `0` to `EBI2_XMEM_CFG` to disable power-save mode, and clears all chip-select enable bits.
- It then iterates each available child DT node, reads its `reg` property as the chip-select index, validates that the index is in the 0..5 range, and calls `qcom_ebi2_setup_chipselect()`.
- `qcom_ebi2_setup_chipselect()` enables the selected chip-select in the base register, scans the supported DT properties in `xmem_props[]`, caps out-of-range values, accumulates `slowcfg` and `fastcfg`, logs the chosen register images, and writes any non-zero timing configurations into the corresponding XMEM registers.
- If at least one child was configured, probe finally calls `of_platform_default_populate()` to instantiate the downstream devices.
- Error exits unwind the enabled clocks in reverse order.

## Dependencies

- Clock framework for `ebi2x` and `ebi2`.
- DT child enumeration and property parsing for `reg` and `qcom,xmem-*` timing properties.
- MMIO resource mapping via `devm_ioremap_resource()`.

## Integration Points

- Downstream parallel flash or peripheral child devices depend on this driver to enable and time their chip-select windows before population.
- DT bindings are the main policy input: every timing field written by the driver comes from child-node properties.
- Logging from `dev_info()` exposes the final slow/fast timing words, which is useful for board bring-up and validation.

## Risks

- Invalid child `reg` values above 5 are logged and skipped, which can leave expected peripherals absent without failing the whole bus.
- The driver silently omits any timing register write when the assembled config word is zero, so a binding intending explicit zero-valued fields depends on reset defaults.
- Clock enable succeeds before all child validation, so malformed DT can still transiently power/configure the bus during a failed probe.

## Test/Build Signals

- Build signal: registration is through `module_platform_driver(qcom_ebi2_driver)`.
- Runtime signal: probe should log each configured chip select’s SLOW and FAST register image.
- Integration signal: child platform devices only appear if at least one valid child node exists and the bus setup completed.
- Failure signal: clock, MMIO, or DT parsing errors abort probe before child population.
