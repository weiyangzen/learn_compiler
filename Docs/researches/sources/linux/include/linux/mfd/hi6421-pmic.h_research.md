# Research: sources/linux/include/linux/mfd/hi6421-pmic.h

## Purpose
This header defines the common PMIC register addressing and core data for HiSilicon Hi6421 devices. It mainly supports regmap-based access and over-current protection debounce configuration.

## Important APIs/Data Structures
`HI6421_REG_TO_BUS_ADDR(x)` maps logical registers to the 4-byte-strided bus address space. `HI6421_REG_MAX` defines the logical maximum register. OCP debounce constants identify register `0x51` and masks/values for debounce time, debounce enable, and automatic stop. `struct hi6421_pmic` holds the parent regmap, and `enum hi6421_type` distinguishes base Hi6421 from Hi6421 V530.

## Control Flow
There is no executable control flow. The MFD or regulator driver converts logical register numbers to bus addresses, configures OCP behavior through masked regmap updates, and passes the shared regmap to children.

## Dependencies
The header assumes `struct regmap` is visible to users; it does not include regmap itself. It is generally consumed from PMIC MFD and regulator implementation files.

## Integration Points
Regulator and PMIC core code use the same strided addressing macros. Variant type values integrate with device match data or platform data for version-specific behavior.

## Risks
Forgetting the stride conversion will access the wrong bus offsets. OCP debounce values are raw hardware encodings, so user-facing debounce times must be translated carefully.

## Test/Build Signals
Build signals include Hi6421 PMIC and regulator drivers compiling. Runtime signals include successful regmap reads at strided addresses and correct OCP debounce configuration observed during regulator fault handling.
