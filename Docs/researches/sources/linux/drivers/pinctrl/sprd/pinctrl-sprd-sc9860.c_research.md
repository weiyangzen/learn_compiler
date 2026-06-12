# Research: sources/linux/drivers/pinctrl/sprd/pinctrl-sprd-sc9860.c

## Purpose
This file is the Spreadtrum SC9860 SoC-specific pinctrl driver wrapper. It contributes the complete SC9860 pin inventory and platform-driver binding, then delegates all runtime pinctrl, pinmux, and pinconf behavior to the generic Spreadtrum core in `pinctrl-sprd.c`.

## Important APIs/Data Structures
The central data is `enum sprd_sc9860_pins`, where every enum value is encoded with `SPRD_PIN_INFO(num, type, offset, width, reg)`. The first entries describe `GLOBAL_CTRL_PIN` bitfields in global control registers, followed by a large list of `COMMON_PIN` pads and `MISC_PIN` variants.

`sprd_sc9860_pins_info[]` converts those encoded enum values into `struct sprd_pins_info` records through `SPRD_PINCTRL_PIN()`. The array is the only SoC data passed to the core. `sprd_pinctrl_probe()` calls `sprd_pinctrl_core_probe(pdev, sprd_sc9860_pins_info, ARRAY_SIZE(...))`.

The platform driver matches `sprd,sc9860-pinctrl`, uses driver name `sprd-pinctrl`, and wires `.remove` and `.shutdown` to the shared helpers declared in `pinctrl-sprd.h`.

## Control Flow
Module registration installs `sprd_pinctrl_driver`. On probe, the file performs no register mapping or DT parsing itself. It hands the static pin table to `sprd_pinctrl_core_probe()`, which maps resources, expands encoded pin metadata into register addresses, parses DT groups, and registers the pinctrl device.

Removal and shutdown are also shared. Removal unregisters the pinctrl device through the core helper, while shutdown asks the core to select the optional `shutdown` pinctrl state.

## Dependencies
This file depends on Linux platform driver, module, and OF match infrastructure plus the local `pinctrl-sprd.h` encoding and probe API. The numeric pin identifiers and type ordering are tightly coupled to the core's `sprd_pinctrl_add_pins()` register-address calculation.

## Integration Points
The device tree compatible string is the external binding point. Internally, the file integrates with `pinctrl-sprd.c` through `sprd_pinctrl_core_probe()`, `sprd_pinctrl_remove()`, and `sprd_pinctrl_shutdown()`. DT child nodes are expected to name pins from this table in their `pins` properties.

## Risks
The table is large and positional. Any missing, duplicate, or misordered encoded pin can shift common or misc register addressing in the core because common/misc offsets are derived from array index minus previous type counts. Global-control bit offsets and widths are also unvalidated here, so incorrect values can write the wrong control bits. The enum values intentionally skip numbers in places; consumers must treat the encoded `.num` as authoritative rather than array index.

## Test/Build Signals
Build coverage comes from compiling the SC9860 platform driver together with `pinctrl-sprd.c`. Useful runtime signals are successful probe for `sprd,sc9860-pinctrl`, absence of "fail to add pins information" or "fail to parse dt properties" logs from the core, and correct DT group resolution for SC9860 pin names. Suspend/shutdown validation should include a DT `shutdown` state if board support relies on it.
