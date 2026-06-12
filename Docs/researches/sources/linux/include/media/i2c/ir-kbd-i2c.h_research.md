# Research: sources/linux/include/media/i2c/ir-kbd-i2c.h

## Purpose
Defines the I2C infrared keyboard/remote receiver state, initialization data, and built-in key decoding selector.

## Important APIs/Data Structures
- DEFAULT_POLLING_INTERVAL sets the fallback polling cadence.
- struct IR_i2c stores I2C clients, rc_dev, repeat suppression state, delayed work, get_key callback, TX state, carrier, duty cycle, and locking.
- enum ir_kbd_get_key_fn selects built-in decoder routines for known board families.
- struct IR_i2c_init_data provides keymap name, device name, protocol bits, polling interval, custom or internal get_key routine, and optional rc_dev.

## Control Flow
The driver periodically polls the RX I2C client using delayed_work, decodes a key via custom or built-in get_key logic, reports through rc-core, and serializes transmit operations with the lock so RX polling does not race TX.

## Dependencies
- media/rc-core.h
- I2C, delayed_work, and mutex types from kernel headers included by consumers.

## Integration Points
- Bridges legacy I2C IR receivers into the rc-core input/keymap framework.
- Supports optional transmit client state for IR blasters.

## Risks
- Polling interval of zero means default, which may be too slow or too fast for a board.
- Custom get_key callbacks must fill protocol, scancode, and toggle consistently or repeat suppression breaks.
- RX/TX locking is important on shared I2C devices.

## Test/Build Signals
Build ir-kbd-i2c users and test keydown/repeat behavior, selected keymap/protocol, polling latency, and TX/RX coexistence where transmit is present.
