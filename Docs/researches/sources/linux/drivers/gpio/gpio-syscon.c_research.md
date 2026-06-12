# Research: sources/linux/drivers/gpio/gpio-syscon.c

## Purpose
This is a small generic GPIO provider for GPIO-like bits inside syscon/regmap register blocks. It supports input-only, output-only, and optional direction-control variants for known SoC integration cases.

## Important APIs/Data Structures
`struct syscon_gpio_data` describes feature flags, GPIO count, bit offsets, optional direction offsets, and an optional hardware-specific setter. `struct syscon_gpio_priv` stores the gpiochip, syscon regmap, match data, and bit offsets from `gpio,syscon-dev`. Generic callbacks are `syscon_gpio_get()`, `syscon_gpio_set()`, `syscon_gpio_dir_in()`, and `syscon_gpio_dir_out()`. Special setters include `rockchip_gpio_set()` for write-mask registers and `keystone_gpio_set()` for locked set-only semantics.

## Control Flow
`syscon_gpio_probe()` allocates private data, gets match data, obtains a regmap either from the `gpio,syscon-dev` phandle or from the parent syscon node, parses optional register offsets, populates callbacks according to feature flags, and registers the gpiochip. Bit addressing converts a logical GPIO offset into a 32-bit syscon register plus bit position.

## Dependencies
The driver depends on OF matching, MFD syscon lookup, regmap, platform devices, and gpiolib. Supported compatibles are `cirrus,ep7209-mctrl-gpio`, `ti,keystone-dsp-gpio`, and `rockchip,rk3328-grf-gpio`.

## Integration Points
The driver is an adapter between DT-described syscon regions and GPIO consumers. It may share the parent regmap with unrelated syscon users, so all writes go through regmap update/write operations.

## Risks
Probe logs but does not abort if offset cells are missing when a separate phandle is used, so zero offsets can be used unintentionally. Direction callbacks ignore `regmap_update_bits()` return values when changing direction. Device-specific setters have unusual semantics: Keystone ignores attempts to clear outputs, and Rockchip requires write-mask behavior.

## Test/Build Signals
Build requires `CONFIG_MFD_SYSCON`, regmap, OF, and gpiolib. Runtime validation should confirm each compatible's bit numbering, phandle offset parsing, parent-regmap fallback, and output writes that cross 32-bit register boundaries.
