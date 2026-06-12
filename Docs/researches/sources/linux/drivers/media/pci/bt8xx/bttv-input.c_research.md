# Research: sources/linux/drivers/media/pci/bt8xx/bttv-input.c

## Purpose
Adds infrared remote-control support for selected bttv boards, covering GPIO-polled remotes, GPIO interrupt remotes, a legacy RC5 decoder, and I2C IR receiver instantiation.

## Important APIs/Data Structures
`struct bttv_ir` stores rc-core device state, GPIO masks, polling timer, and RC5 decode state. Public entry points are `bttv_input_init()`, `bttv_input_fini()`, `bttv_input_irq()`, and `init_bttv_i2c_ir()`. `get_key_pv951()` is a board-specific I2C key reader for `ir-kbd-i2c`.

## Control Flow
`bttv_input_init()` checks `has_remote`, allocates `bttv_ir` and `rc_dev`, selects masks and keymap by card type, configures GPIO direction or RC5 reset GPIO, starts polling/timing as needed, and registers the rc-core device. GPIO interrupt dispatch calls either the RC5 edge collector or the simple key handler. Polling timers periodically read GPIO, extract key bits, and emit `rc_keydown_notimeout()`/`rc_keyup()` events. RC5 mode timestamps GPIO transitions, decodes Manchester pairs after a timer, and emits RC5 scancodes. `init_bttv_i2c_ir()` creates an `ir_video` I2C client, optionally with PV951-specific platform data.

## Dependencies
Depends on rc-core, input core, timers, I2C, `ir-kbd-i2c`, board IDs from `bttv.h`, GPIO helpers from `bttv-gpio.c`, and IRQ dispatch from `bttv-driver.c`.

## Integration Points
The core probe calls `init_bttv_i2c_ir()` and `bttv_input_init()` unless `disable_ir` is set. The main IRQ handler forwards `BT848_INT_GPINT` to `bttv_input_irq()`. Registered rc devices expose remote key events to userspace through the input subsystem.

## Risks
Board support is table-driven inside a large switch; incorrect masks produce stuck keydown, missed keyup, or GPIO conflicts. RC5 decoding is explicitly legacy and timing-sensitive. `bttv_input_fini()` unregisters the rc device and then calls `rc_free_device()` on the same pointer, which must match rc-core ownership expectations in this tree. GPIO IRQ reset toggles pin 4 and may affect boards with different wiring.

## Test/Build Signals
Build requires rc-core, input, I2C, and the bttv headers. Runtime signals include an `rc` input device named `bttv IR`, correct keymap selection per board, no timer activity after removal, I2C IR clients appearing for supported receivers, and GPIO IRQs not triggering lockup masking in the core interrupt handler.
