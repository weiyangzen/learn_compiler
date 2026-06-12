# Research: sources/linux/drivers/base/regmap/Kconfig

## Purpose
This Kconfig file defines the build-time feature switches for the regmap subsystem and its bus or backend adapters. It is not runtime logic; it controls when the regmap core and related support objects are compiled.

## Important APIs/data structures
The important entities are configuration symbols rather than C APIs: `REGMAP`, `REGMAP_KUNIT`, `REGMAP_BUILD`, and bus/backend selectors such as `REGMAP_AC97`, `REGMAP_I2C`, `REGMAP_SPI`, `REGMAP_MMIO`, `REGMAP_IRQ`, `REGMAP_RAM`, `REGMAP_MDIO`, and others.

## Control flow
The file establishes that `REGMAP` is typically auto-enabled when some regmap transport or consumer exists. `REGMAP_KUNIT` selects `REGMAP_RAM` for tests, and `REGMAP_BUILD` exists mainly to make KUnit-oriented builds possible even when no in-tree user would otherwise select regmap.

The rest of the symbols are mostly transport-specific tristates or simple booleans with dependency constraints on their underlying subsystem, such as `I2C`, `SPI`, `I3C`, `SOUNDWIRE`, `PHYLIB`, or `FSI`.

## Dependencies
Dependencies are pure Kconfig relationships. The core symbol depends indirectly on enabled transports, while each backend symbol depends on the transport stack it wraps.

## Integration points
`Makefile` consumes these symbols to decide which `.o` files are built. Subsystems that want regmap support generally `select REGMAP_*` rather than relying on manual user configuration. KUnit test coverage hooks in through `REGMAP_KUNIT` and `REGMAP_BUILD`.

## Risks
Misconfigured selects can silently drop needed regmap transport objects from the build. The defaulting behavior for `REGMAP` is broad, so diagnosing why it is on is easy, but diagnosing why a specific backend object is missing still requires tracing the Kconfig chain.

## Test/build signals
The main signals are compile-time: enabling a transport symbol should pull in the expected adapter object, and enabling `REGMAP_KUNIT` should also enable the RAM backend required by tests.
