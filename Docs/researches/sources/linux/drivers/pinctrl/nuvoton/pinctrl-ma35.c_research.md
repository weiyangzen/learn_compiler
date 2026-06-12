# Research: sources/linux/drivers/pinctrl/nuvoton/pinctrl-ma35.c

## Purpose
This file implements the common Nuvoton MA35 pinctrl, pinmux, pinconf, GPIO, and GPIO-IRQ support. It is SoC-table driven: a chip-specific file supplies `struct ma35_pinctrl_soc_info` with pin descriptors and a register-field-to-pin-number mapping, while this file handles probing, device-tree parsing, register programming, GPIO registration, interrupt demux, and power-management state forcing.

## Important APIs and Data Structures
- Register definitions: MFP syscon offsets, GPIO-bank register offsets, mode constants, pull-select masks, interrupt enable masks, drive-strength masks, and voltage constants.
- `gpio_group_name`: fixed names for up to 14 GPIO banks, `gpioa` through `gpion`.
- `ds_1800mv_tbl` and `ds_3300mv_tbl`: drive-strength lookup tables used by generic pinconf `PIN_CONFIG_DRIVE_STRENGTH`.
- `struct ma35_pin_setting`: parsed per-pin mux/config data from device tree, including MFP offset, bit shift, mux value, config pointer, and config count.
- `struct ma35_pin_bank`: runtime state for one GPIO bank, including MMIO base, clock, parent IRQ, bank index, pin count, validity flag, fwnode, `gpio_chip`, IRQ type/enables, syscon regmap, and device pointer.
- `struct ma35_pin_ctrl`: collection of GPIO banks and pin totals.
- `struct ma35_pinctrl`: top-level driver state, including pinctrl device, SoC info, syscon regmap, dynamically parsed groups, and functions.
- Pinctrl callbacks: group count/name/pins and `ma35_pinctrl_dt_node_to_map_func()`.
- Pinmux callbacks: function count/name/groups and `ma35_pinmux_set_mux()`.
- Pinconf callbacks: `ma35_pinconf_get()` and `ma35_pinconf_set()` for pull, drive strength, Schmitt, slew rate, output-enable, and power-source settings.
- GPIO callbacks: direction input/output, get, set, and request-time mux-to-GPIO behavior.
- IRQ callbacks: ACK, mask, unmask, set-type, and chained demux.
- Exported APIs: `ma35_pinctrl_probe()`, `ma35_pinctrl_suspend()`, and `ma35_pinctrl_resume()`.

## Control Flow
`ma35_pinctrl_probe()` validates the SoC info, allocates driver state and a pinctrl descriptor, looks up the `nuvoton,sys` syscon regmap, discovers GPIO child nodes, parses pinctrl function/group child nodes, registers the pinctrl device, enables it, and finally registers GPIO chips for each valid bank.

GPIO bank discovery allocates 14 bank slots, assigns names and bank numbers, then walks GPIO-controller child nodes. For each child, `ma35_get_bank_data()` maps bank MMIO, obtains an IRQ, sets `nr_pins` to 16, gets the bank clock, and enables it. Valid banks are later exposed through `devm_gpiochip_add_data()`.

Device-tree pinctrl parsing first counts non-GPIO child nodes as functions and their children as groups. Each group must provide `nuvoton,pins` as triples of bank/register selector, pin selector, and mux value. The parser converts each triple into MFP register offset, bit shift, mux value, and a pin number via `info->get_pin_num()`.

When a mux group is selected, `ma35_pinmux_set_mux()` iterates parsed `ma35_pin_setting` entries and updates the relevant 4-bit MFP field in the syscon regmap.

GPIO request forces a pin back to GPIO by clearing the matching 4-bit MFP field. Direction and set/get callbacks operate on bank-local GPIO registers. IRQ support demultiplexes the bank interrupt by reading `INTSRC` and dispatching each set bit through the GPIO IRQ domain.

Suspend and resume call `pinctrl_force_sleep()` and `pinctrl_force_default()`.

## Dependencies
- Linux pinctrl core, generic pinconf, generic pinmux functions, GPIO library, GPIO IRQ helpers, regmap, syscon, clock, firmware-node, OF, and platform-device APIs.
- Requires `pinctrl-ma35.h` for SoC info and pin data declarations.
- Requires an SoC-specific companion such as `pinctrl-ma35d1.c` to call `ma35_pinctrl_probe()` with valid pin descriptors.
- Device tree must provide `nuvoton,sys`, GPIO-controller child nodes with MMIO/clock/IRQ resources, and non-GPIO pinctrl function/group nodes.

## Integration Points
- `PINCTRL_MA35` builds this object as the common implementation.
- SoC files call `ma35_pinctrl_probe()` from their platform-driver probe routines.
- Device-tree pinctrl consumers use function node names, group node names, and `nuvoton,pins` triples to create mux maps.
- Generic pinconf consumers use standard packed config parameters rather than custom MA35-specific config names.
- GPIO consumers interact through registered `gpio_chip` instances, and interrupt consumers use the gpiochip IRQ domain.

## Risks
- `ma35_pinctrl_parse_functions()` uses a static `grp_index`. If more than one MA35 pinctrl instance were probed, that static index could retain state across probes.
- `ma35_pinctrl_get_soc_data()` increments a bank id for each GPIO child without an explicit bound check against 14 banks.
- Bank validity is based on `!ma35_get_bank_data(bank)`, while failures are otherwise skipped. Missing clocks or MMIO can silently leave banks invalid apart from later warnings.
- Pinconf helpers assume the computed bank exists and has a mapped `reg_base`; malformed pin numbers from device-tree triples could dereference invalid bank state.
- The IRQ type handler maps both edge and level high/low requests to `handle_edge_irq`, which should be verified against MA35 interrupt hardware semantics.
- Mux writes use read-modify-write on the syscon regmap without a local lock; concurrent pinmux operations rely on framework serialization or regmap behavior.

## Test and Build Signals
- Build signal requires `CONFIG_PINCTRL_MA35=y`, selected by an SoC option such as `CONFIG_PINCTRL_MA35D1`.
- Probe should report clear errors for missing `nuvoton,sys`, bad SoC info, failed DT parsing, failed pinctrl registration, or GPIO chip registration failure.
- Device-tree tests should validate `nuvoton,pins` triple counts, valid bank/shift conversions, function/group map creation, and generic pinconf parsing.
- Runtime tests should cover mux selection, GPIO direction and value operations, interrupt delivery for rising/falling/both-edge cases, pull-up/down/disable, drive strength at both voltage settings, Schmitt, slew rate, output-enable, and suspend/resume state changes.
