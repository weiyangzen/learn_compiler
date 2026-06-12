# Research: sources/linux/drivers/usb/typec/tcpm/tcpci_mt6360.c

## Purpose

This file implements the platform driver for the MediaTek MT6360 USB Type-C Port Controller Interface block. The MT6360 TCPC is exposed through a parent device regmap, so this driver does not create its own bus regmap; it retrieves the parent regmap, applies chip-specific initialization, registers the generic TCPCI port, and forwards the named platform IRQ into the TCPCI interrupt handler.

The driver is intentionally compact: it provides only an initialization callback and an IRQ bridge. TCPCI/TCPM own the Type-C and Power Delivery policy behavior after registration.

## Important APIs and Data Structures

- `struct mt6360_tcpc_info`: per-device state containing `struct tcpci_data`, the registered `struct tcpci *`, the device pointer, and the platform IRQ number.
- `mt6360_tcpc_write16()`: helper using `regmap_raw_write()` for 16-bit TCPC/vendor registers.
- `mt6360_tcpc_init()`: TCPCI callback that resets and configures MT6360-specific timing, PHY, debounce, VCONN current limit, and mode-control registers.
- `tcpci_register_port()` and `tcpci_unregister_port()`: register and unregister the generic TCPCI port using the populated `tcpci_data`.
- `tcpci_irq()`: handles TCPCI alerts after the platform IRQ fires.
- Platform, power-management, and device-tree APIs include `platform_get_irq_byname()`, `dev_get_regmap()`, `devm_request_threaded_irq()`, `device_init_wakeup()`, `platform_set_drvdata()`, and `SIMPLE_DEV_PM_OPS`.

## Control Flow

`mt6360_tcpc_probe()` allocates state, stores the device pointer, obtains the parent regmap, resolves the named IRQ `"PD_IRQB"`, assigns `mt6360_tcpc_init` to `tdata.init`, registers the TCPCI port, requests a threaded IRQ, marks the device wakeup-capable, and stores driver data.

`mt6360_tcpc_init()` performs a software reset, waits 1-2 ms, masks all TCPC alerts, enables I2C timeout reset with a 200 ms timeout, configures CC debounce, sets DRP toggle timing and source duty control, enables VCONN current limiting, enables a 40 ms CC-open behavior on PMIC undervoltage, enables Rpdet one-shot detection, programs BMC PHY registers, and finally turns shipping mode off while enabling auto-idle.

The IRQ thread `mt6360_irq()` only retrieves driver state and calls `tcpci_irq(mti->tcpci)`. No local alert decoding is done in this file.

Remove disables the IRQ and unregisters the TCPCI port. Suspend and resume toggle IRQ wake only when the device is configured as a wakeup source.

## Dependencies

The file depends on Linux platform-device, interrupt, OF, regmap, module, TCPM, and TCPCI interfaces. It requires the parent device to expose a regmap through `dev_get_regmap(pdev->dev.parent, NULL)`.

Runtime platform data must provide a named IRQ `"PD_IRQB"` and a compatible string of `"mediatek,mt6360-tcpc"`. Because no regulator callbacks are installed here, source VBUS control is expected to be handled outside this driver or not required for the supported integration.

## Integration Points

The driver integrates with the generic TCPCI core through `struct tcpci_data`. The only callback populated is `init`, so generic TCPCI behavior remains responsible for normal register access, alert handling, and TCPM state-machine notification after initialization.

The IRQ line integrates platform hardware with the TCPCI core by directly calling `tcpci_irq()`. Power management integrates with system wake by enabling IRQ wake in suspend and disabling it in resume when `device_may_wakeup()` is true.

## Risks

- Probe depends on a parent regmap; if the parent MFD or platform device is not initialized as expected, the TCPC cannot bind.
- The IRQ is looked up by the exact name `"PD_IRQB"`, so device descriptions must match this string.
- All initialization writes are sequential and fail-fast. A single failed vendor-register write aborts TCPCI initialization.
- The comment for DRP duty control contains a spelling mistake, but the write value is still significant because it programs vendor timing.
- This driver masks TCPC alerts during init and then relies on the TCPCI core to configure alert handling afterward; changes to generic TCPCI initialization order could affect interrupt behavior.
- No local VBUS or VCONN operation callbacks are provided apart from vendor VCONN current-limit setup, so board-level expectations must align with generic TCPCI capabilities.

## Test and Build Signals

Build coverage should verify the driver compiles with platform-device, OF, regmap, interrupt, TCPM, and TCPCI support. There should be no direct dependency on I2C client APIs because this TCPC is reached through a parent regmap.

Runtime signals include successful parent-regmap lookup, successful `"PD_IRQB"` acquisition, completion of all initialization register writes, successful `tcpci_register_port()`, IRQ delivery into `tcpci_irq()`, clean unregister on remove, and suspend/resume wake-IRQ toggling when wakeup is enabled.
