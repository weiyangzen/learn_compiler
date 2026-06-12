# Research: sources/linux/include/linux/mfd/max77693-common.h

## Purpose
This header defines common shared state for the MAX77693, MAX77705, and MAX77843 MFD family. It abstracts the physical I2C clients, regmaps, regmap IRQ chip data, chip type, and parent IRQ used by related child drivers.

## Important APIs/Data Structures
`enum max77693_types` identifies unknown, MAX77693, MAX77705, and MAX77843 devices. `struct max77693_dev` stores the parent device, primary PMIC/charger/flash I2C client, MUIC client, optional haptic client for MAX77693, optional charger client for MAX77843, chip type, regmaps for PMIC/MUIC/haptic/charger/LED blocks, IRQ chip data for LED/TOPSYS/charger/MUIC domains, and the parent IRQ.

## Control Flow
The family MFD core detects the chip type, creates the relevant I2C clients/regmaps, configures block-specific IRQ chips, and registers child devices. Child drivers select the appropriate regmap and IRQ domain from `struct max77693_dev` based on function and chip type.

## Dependencies
The header relies on Linux device, I2C, regmap, and regmap IRQ types supplied by including users. It intentionally centralizes state shared across related Maxim family drivers.

## Integration Points
Integration points include PMIC/TOPSYS, charger, flash/RGB LED, MUIC, haptic, and MAX77843-specific charger children. It also provides the common state used by MAX77705 definitions in the same family.

## Risks
Several pointers are chip-specific and can be NULL for other variants; child drivers must check `type` before accessing haptic, charger, or LED regmaps. The primary I2C address comment differs by functional block, so using the wrong regmap can silently target another subdevice. IRQ chip data is split by function and must be wired to the matching child.

## Test/Build Signals
Build signals include MAX77693, MAX77705, and MAX77843 family children compiling against the shared state. Runtime signals include correct chip type detection, creation of only the relevant I2C clients/regmaps, successful IRQ fanout for LED/TOPSYS/charger/MUIC blocks, and NULL-safe behavior for unsupported subdevices.
