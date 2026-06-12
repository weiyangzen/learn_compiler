# Research: sources/linux/drivers/input/keyboard/pinephone-keyboard.c

## Purpose
I2C driver for the Pine64 PinePhone keyboard case. It validates keyboard firmware, reports a 6x12 matrix with an FN layer, and optionally exposes a nested SMBus adapter for devices behind the keyboard.

## Important APIs and Data Structures
`struct pinephone_keyboard` contains an optional `i2c_adapter`, input device, double scan buffers, CRC8 table, per-column FN state, buffer selector, and current FN pressed state. `ppkb_keymap` defines base and FN-layer matrix entries. Register macros define identity, scan CRC/data, config, and firmware SMBus command bridge.

## Control Flow
Probe enables `vbat`, reads device info, verifies `KB` identity and matrix size, disables scanning by default, optionally registers child I2C adapter from an `i2c` child node, initializes CRC, allocates input, builds a 12-row logical keymap, registers input, and requests threaded IRQ. Open enables scanning; close disables it. IRQ calls `ppkb_update()`, which reads CRC plus column bytes, validates CRC8, diffs old/new buffers, selects base or FN-layer scan codes, tracks FN state for releases, and reports events.

## Dependencies
Depends on I2C SMBus block/byte operations, CRC8 helpers, regulator API, OF child nodes, matrix keypad helpers, threaded IRQs, and input core.

## Integration Points
I2C driver `pinephone-keyboard`, compatible `pine64,pinephone-keyboard`. It can host an auxiliary I2C adapter for the keyboard firmware's SMBus tunnel.

## Risks
CRC failure drops an entire scan update. FN state handling must preserve release keycode identity across layer changes. SMBus bridge command polling can return `-EIO` on firmware failure.

## Test and Build Signals
Validate identity/matrix checks, scan enable/disable, CRC rejection, FN-layer press/release behavior, IRQ delivery, and optional child adapter transactions.
