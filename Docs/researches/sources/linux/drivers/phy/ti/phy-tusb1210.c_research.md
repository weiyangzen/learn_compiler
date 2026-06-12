# Research: sources/linux/drivers/phy/ti/phy-tusb1210.c

## Purpose
This file implements the TI TUSB1210/TUSB1211 ULPI PHY driver. It creates a ULPI-backed generic PHY, manages optional reset/chip-select GPIOs, configures vendor eye-diagram and data-polarity parameters, supports host/device OTG control bits, and optionally exposes TUSB1211 charger detection as a power-supply device.

## Important APIs and Data Structures
`struct tusb1210` stores the device, generic PHY, optional GPIOs, cached OTG/vendor registers, and, under `CONFIG_POWER_SUPPLY`, charger-detection state, delayed work, notifier, and power-supply handle. `tusb1210_ulpi_read()` and `tusb1210_ulpi_write()` wrap ULPI register access with logging. The PHY ops implement `power_on`, `power_off`, and `set_mode`. Charger detection is modeled by `enum tusb1210_chg_det_state`.

## Control Flow
Probe asserts optional reset and chip-select GPIOs, reads `TUSB1210_VENDOR_SPECIFIC2`, applies optional `ihstx`, `zhsdrv`, and `datapolarity` properties, writes the result, optionally initializes charger detection, creates the ULPI PHY, and stores drvdata. Power-on sets reset/CS high, waits 50 ms, and restores vendor-specific configuration. Set-mode edits `ULPI_OTG_CTRL` for host or device operation and caches the final value. Charger detection, when enabled for TUSB1211, runs through delayed-work states: connect, start detection, read DCP/SDP result, cleanup/restore registers, connected, disconnecting, reset, and disconnected.

## Dependencies
The driver depends on the ULPI bus/regs APIs, generic PHY ULPI helpers, GPIO descriptors, device properties, workqueues, and optionally the power-supply subsystem. It matches ULPI vendor/device IDs for TUSB1210 and TUSB1211.

## Integration Points
USB controllers use the ULPI-created generic PHY. Board properties tune signal parameters. Optional `linux,phy_charger_detect` on the parent enables the power-supply integration, and known charger power-supply names are queried to infer VBUS presence. Runtime PM of the parent USB controller is used while charger detection needs ULPI access.

## Risks
Charger detection supports only TUSB1211 and only known charger names in `tusb1210_chargers`; other boards will not report online status correctly. ULPI failures trigger PHY reset and limited retries, but repeated failures end detection with degraded type information. `set_mode` performs a two-step write for host/device transitions, so ULPI errors mid-sequence can leave partial state. Optional GPIO polarity and availability must match board wiring.

## Test and Build Signals
Build coverage depends on ULPI and generic PHY support; charger detection also requires `CONFIG_POWER_SUPPLY`. Probe should detect the ULPI ID, apply vendor-specific properties, and create the PHY. Runtime validation includes host/device mode changes reflected in `ULPI_OTG_CTRL`, power GPIO behavior, restored tuning after reset, and power-supply properties reporting SDP/DCP/current limits on supported TUSB1211 boards.
