# Research: sources/linux/include/linux/mfd/max14577-private.h

## Purpose
This private header defines the internal register, IRQ, regmap, and device-state contract for Maxim MAX14577 and MAX77836 MFD support. It covers MUIC, charger, PMIC, and fuel-gauge register maps, charger-type interpretation, bit masks, voltage/current limits, nested IRQ IDs, and small regmap helper wrappers.

## Important APIs/Data Structures
I2C address macros identify PMIC, MUIC, and fuel-gauge slave addresses. `enum maxim_device_type` distinguishes MAX14577 and MAX77836. Register enums cover MAX14577 MUIC/charger registers, MAX77836 PMIC registers, and MAX77836 fuel-gauge registers.

Bit macros describe device ID fields, MUIC status/control fields, charger detection control, charger control registers, PMIC interrupt and LDO fields, and charger current/voltage ranges. `enum max14577_muic_charger_type` merges charger type values for both chips, with MAX77836-only values marked by ORed high bits. `enum max14577_irq` defines MUIC/charger and MAX77836 TOPSYS IRQ IDs.

`struct max14577` stores device/client pointers for the MUIC/charger and PMIC addresses, device type, regmaps, IRQ chip data, and parent IRQ. Inline helpers wrap regmap read, bulk read/write, write, and update-bits operations.

## Control Flow
The MFD core detects the chip, creates regmaps for the available I2C clients, configures regmap IRQ chips, and exposes child devices. MUIC and charger children read status registers, decode charger type and fault fields, and update control registers through the inline helpers. MAX77836 paths additionally use PMIC and fuel-gauge register definitions.

## Dependencies
The header depends on Linux I2C and regmap APIs, `BIT()` from common kernel headers, and child drivers that share the `struct max14577` instance.

## Integration Points
Integration points include MUIC cable detection, charger/power-supply control, regulator LDO/Safeout control, PMIC thermal/top interrupt handling, fuel-gauge access for MAX77836, and regmap IRQ delivery.

## Risks
The register map is shared across two related chips with incompatible meanings for some bit values; consumers must check `dev_type` before interpreting reserved or MAX77836-specific states. `max14577_read_reg()` writes `*dest` even if `regmap_read()` fails, so callers should honor the return code. One macro references `MAX77836_CDETCTRL1_CDDLY_SHIFT`, while the nearby shift macro is named `MAX77836_CDETCTRL1_CDLY_SHIFT`; that spelling mismatch is a build-risk signal if the mask is compiled. Current-limit conversions must use the chip-specific range constants.

## Test/Build Signals
Build signals include MAX14577/MAX77836 MFD, MUIC, charger, regulator, PMIC IRQ, and fuel-gauge users compiling against all macros. Runtime signals include correct chip detection, creation of expected I2C/regmap clients, MUIC charger-type decoding, charger current/voltage programming within documented ranges, and nested IRQ delivery for INT1/INT2/INT3 and TOPSYS events.
