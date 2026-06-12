# Research: sources/linux/drivers/regulator/sy7636a-regulator.c

## Purpose
This file implements the SY7636A VCOM regulator subdriver for e-paper power management. It exposes one `vcom` voltage regulator, reports its programmed VCOM voltage, controls enable through PMIC registers, and reports power-good status through a GPIO.

## Important APIs and Data Structures
`struct sy7636a_data` stores the parent regmap plus power-good, chip enable, and VCOM enable GPIO descriptors. `sy7636a_vcom_volt_ops` provides custom `.get_voltage` and `.get_status` callbacks plus regmap-backed enable, disable, and is-enabled operations. The static descriptor `desc` maps enable control to `SY7636A_REG_OPERATION_MODE_CRL`.

## Control Flow
Probe gets the parent regmap, inherits the parent OF node, requests the mandatory `epd-pwr-good` GPIO, enables the optional `vin` regulator, requests optional `enable` and `vcom-en` GPIOs, waits for wakeup if the enable GPIO exists, writes zero to the power-on delay register, and registers the `vcom` regulator. The voltage getter reads low and high VCOM adjustment registers, combines the fields, masks them, and scales to microvolts. Status reads the power-good GPIO.

## Dependencies
The driver depends on the SY7636A MFD header, parent regmap, GPIO descriptors, regulator consumer and provider APIs, platform devices, and module support.

## Integration Points
The parent SY7636A MFD creates the `sy7636a-regulator` platform device and owns the regmap. Device tree provides a `regulators` child containing `vcom`, plus GPIOs and optional `vin` supply. Consumers use regulator APIs for enable and voltage readback.

## Risks
`sy7636a_get_status()` retrieves driver data from `rdev->dev.parent`, so parent/child driver-data relationships must remain as expected. The driver only reads VCOM voltage; it does not provide a set-voltage operation. Optional GPIOs influence hardware sequencing but are not directly tied into regulator enable callbacks beyond initial probe setup.

## Test and Build Signals
Build should cover the SY7636A MFD header, GPIO, platform, and regulator frameworks. Runtime testing should verify parent regmap discovery, mandatory power-good GPIO handling, optional `vin` supply enable, wakeup delay, power-on delay register programming, VCOM voltage calculation from high/low registers, and status reporting from the GPIO.
