# Research: sources/linux/drivers/mfd/Kconfig

## Purpose
This `Kconfig` file defines the configuration surface for Linux MFD drivers. For the listed source subset it declares the symbols that enable AAT2870, AC100, Marvell 88PM800/805/860x/886, ABX500, and AB8500 support, along with their bus, OF, regmap, IRQ, and core dependencies.

## Important APIs and Data Structures
- The relevant config symbols are `MFD_AAT2870_CORE`, `MFD_AC100`, `MFD_88PM800`, `MFD_88PM805`, `MFD_88PM860X`, `MFD_88PM886_PMIC`, `ABX500_CORE`, and `AB8500_CORE`.
- Common selected features include `MFD_CORE`, `REGMAP_I2C`, `REGMAP_IRQ`, and bus-specific dependencies such as `I2C`, `I2C=y`, `SUNXI_RSB`, and `OF`.
- `AB8500_CORE` depends on `ABX500_CORE && MFD_DB8500_PRCMU`.

## Control Flow
Kconfig does not execute at runtime. Its control role is build-time: each symbol gates compilation in `drivers/mfd/Makefile`, constrains legal configurations, and communicates when child-function drivers must be selected separately.

The file is organized under the `HAS_IOMEM` MFD menu, with individual config blocks specifying prompt type, dependency expressions, selected helper frameworks, and help text.

## Dependencies
- AAT2870 requires built-in I2C, GPIO library support or compile test, and legacy GPIOLIB.
- AC100 depends on `SUNXI_RSB`.
- 88PM800/805 depend on I2C and select regmap I2C, regmap IRQ, and MFD core.
- 88PM860X is bool-only, requires built-in I2C, and selects regmap I2C and MFD core.
- 88PM886 is bool-only, requires built-in I2C and OF, and selects regmap I2C, regmap IRQ, and MFD core.
- AB8500 requires ABX500 core and DB8500 PRCMU support.

## Integration Points
- The Makefile consumes these symbols to build the corresponding objects.
- The help text sets expectations that these are core/API drivers and that functional children such as regulators, RTCs, codecs, chargers, and input drivers are selected elsewhere.
- The bool/tristate choices influence whether downstream child drivers can be modular and whether dependencies must be built in.

## Risks
- The listed `Kconfig` text contains apparent duplicated lines elsewhere in the file, such as duplicated `config MFD_ENE_KB3930`; that is a parse/build signal for this source tree even outside the work item drivers.
- Bool-only symbols such as `MFD_88PM860X`, `MFD_88PM886_PMIC`, `ABX500_CORE`, and `AB8500_CORE` constrain modularity.
- Missing `select REGMAP_IRQ` for `MFD_88PM860X` may be intentional because that driver uses a custom IRQ controller, but it differs from the PM800/805/886 pattern.
- Dependency errors here can silently remove drivers from build coverage.

## Test and Build Signals
- Kconfig validation should parse the full file and verify each relevant symbol appears in generated `.config` as expected.
- Matrix builds should cover each listed symbol enabled alone where possible and paired configurations such as PM800+PM805 and ABX500+AB8500.
- The expected object mappings are verified in `sources/linux/drivers/mfd/Makefile`.
