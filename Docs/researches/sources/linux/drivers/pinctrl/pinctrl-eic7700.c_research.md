# Research: sources/linux/drivers/pinctrl/pinctrl-eic7700.c

## Purpose
This driver implements pinctrl, pinmux, and pinconf support for the ESWIN EIC7700 SoC. It exposes a fixed table of 164 pins with per-pin function slots, builds function group lists, applies pad configuration, and programs RGMII voltage mode based on a regulator.

## Important APIs/Data Structures
- `struct eic7700_pin` stores up to eight function selectors per pin.
- `struct eic7700_pinctrl` stores MMIO base, pinctrl descriptor, function count, and flexible-array `struct pinfunction` entries.
- The function enum and `eic7700_functions` map selector IDs to public function names such as `gpio`, `i2c`, `spi`, `rgmii`, `uart`, and `disabled`.
- `EIC7700_PIN()` constructs pin descriptors with per-pin function slot metadata in `drv_data`.

## Control Flow
`eic7700_pinctrl_probe()` allocates state, maps MMIO, obtains `vrgmii`, reads its voltage, programs RGMII0/1 mode-select registers for 1.8 V or 3.3 V, fills the pinctrl descriptor, builds function group arrays from the pin table, registers and initializes pinctrl, then enables it. Pinctrl group callbacks expose one group per pin. Pinconf get/set rejects oscillator and disabled pins, reads/writes the per-pin register, and handles bias, drive strength in microamps, input enable, and Schmitt enable. Pinmux validates that the requested function appears in the pin's slot table, then writes the slot index into `EIC7700_FUNC_SEL`. GPIO request selects `F_GPIO`; GPIO free tries to select `F_DISABLED`; GPIO direction toggles input enable.

## Dependencies
- Platform MMIO, OF, regulator framework, Linux pinctrl/pinmux/pinconf, bitfield helpers, and debugfs sequence output when enabled.
- Compatible string is `eswin,eic7700-pinctrl`.
- Requires a `vrgmii` regulator and valid 1.8 V or 3.3 V reading at probe.

## Integration Points
- Registers as platform driver `pinctrl-eic7700`.
- Device-tree pin nodes use `pinconf_generic_dt_node_to_map_pin`.
- Pinctrl consumers select from automatically built function/group relationships derived from the static pin table.
- RGMII electrical mode is coupled to the regulator voltage, integrating pad setup with board power configuration.

## Risks
- The pin table is large and hand-encoded; missing or wrong function slot indices directly affect mux programming.
- `F_DISABLED` appears as zero-filled default function slots, so disabled group accounting intentionally de-duplicates per pin.
- `gpio_disable_free()` requests `F_DISABLED`, but many pins do not list disabled as a valid function except through default zero slots.
- Probe fails if `vrgmii` is absent or reports any voltage other than exactly 1800000 or 3300000 microvolts.
- Drive strength ranges differ for RGMII/LPDDR_REF_CLK versus other pins.

## Test/Build Signals
- Build requires pinctrl, regulator, platform, OF, and bitfield helpers.
- Runtime validation should cover regulator-voltage programming, pinctrl registration, function group counts, valid and invalid mux selections, GPIO request/free/direction paths, bias and drive-strength limits, and debugfs pinconf output when configured.
