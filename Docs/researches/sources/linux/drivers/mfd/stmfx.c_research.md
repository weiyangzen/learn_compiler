# Research: sources/linux/drivers/mfd/stmfx.c

## Purpose

This file is the I2C MFD core driver for the STMicroelectronics STMFX multi-function expander. It manages the shared regmap, regulator power, chip reset, nested IRQ domain, function-enable policy, suspend/resume state, and child devices for pinctrl, IDD measurement, and touchscreen.

## Important APIs/Data Structures

- `stmfx_regmap_config` defines an 8-bit cached regmap with volatile and writable register predicates.
- `stmfx_cells[]` lists `"stmfx-pinctrl"`, `"stmfx-idd"`, and `"stmfx-ts"` with per-function IRQ resources.
- `stmfx_function_enable()` and `stmfx_function_disable()` are exported for child drivers.
- `stmfx_irq_chip`, `stmfx_irq_ops`, and `stmfx_irq_handler()` implement nested IRQ dispatch.
- `stmfx_chip_init()`, `stmfx_chip_reset()`, and `stmfx_chip_exit()` manage power and identity checks.
- PM callbacks back up and restore system-control and IRQ-output state.

## Control Flow

Probe allocates `struct stmfx`, creates the I2C regmap, initializes the mutex, enables optional VDD, validates chip ID against the I2C address, reads firmware version, resets the chip, creates the IRQ domain, configures IRQ output polarity/type, requests the threaded IRQ, and registers MFD children with the IRQ domain.

On interrupt, the handler reads pending sources, acknowledges non-GPIO sources, and calls `handle_nested_irq()` for each pending source. Suspend backs up key registers, disables the IRQ, and may disable VDD. Resume re-enables VDD, resets the chip, restores registers and IRQ source mask, and enables the IRQ.

## Dependencies

The file depends on I2C, regmap, MFD core, Linux IRQ domains, regulator consumers, OF properties, and STMFX register/function definitions from `<linux/mfd/stmfx.h>`.

## Integration Points

Child drivers call the exported function-enable APIs to activate GPIO, alternate GPIO, touchscreen, or IDD blocks. Nested IRQ numbers are supplied as MFD resources backed by the parent IRQ domain. The driver binds to `"st,stmfx-0300"`.

## Risks

Function-enable logic enforces conflicts between alternate GPIO, touchscreen, and IDD; child drivers must handle `-EBUSY`. `stmfx_irq_mask()` and `_unmask()` use `data->hwirq % 8`, which is appropriate for the single IRQ source register but would not scale to wider masks. Resume resets the chip and relies on saved register images to restore state. Missing or misconfigured client IRQ aborts probe.

## Test/Build Signals

Build should resolve STMFX register macros and exported symbols. Runtime signals include chip ID and firmware logging, successful regulator enable/disable, nested IRQ delivery for pinctrl/IDD/touchscreen resources, conflict rejection in `stmfx_function_enable()`, and state restoration across suspend/resume.
