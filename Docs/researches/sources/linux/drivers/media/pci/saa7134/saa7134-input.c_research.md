# Research: sources/linux/drivers/media/pci/saa7134/saa7134-input.c

## Purpose

`saa7134-input.c` implements infrared remote-control support for saa7134 boards. It supports GPIO-scancode remotes, GPIO raw IR decoding, and I2C IR receiver clients, then exposes them through the Linux rc-core input layer.

## Important APIs/Data Structures

- Module parameters are `disable_ir`, `ir_debug`, and `pinnacle_remote`.
- GPIO decoding uses `struct saa7134_card_ir` fields such as masks, polling interval, raw decode flag, timer, last GPIO value, and `struct rc_dev`.
- `build_key()` extracts scancodes from GPIO state and reports keydown/keyup events.
- Board-specific I2C key functions include FlyDVB Trio, MSI TV@nywhere Plus, Kworld PC150-U, PurpleTV, Behold M6xx, and Pinnacle grey/color handlers.
- Public hooks are `saa7134_input_irq()`, `saa7134_ir_open()`, `saa7134_ir_close()`, `saa7134_input_init1()`, `saa7134_input_fini()`, and `saa7134_probe_i2c_ir()`.
- `saa7134_raw_decode_irq()` converts GPIO edge state into rc-core raw IR events.

## Control Flow

Core early init calls `saa7134_input_init1()`. If the board uses GPIO IR and IR is not disabled, a large board switch selects an rc keymap, GPIO keycode/down/up masks, polling interval, and raw-decode mode. The function allocates `struct saa7134_card_ir` and `struct rc_dev`, fills identity/open/close/map/protocol fields, and registers the rc device.

When users open the rc device, `saa7134_ir_open()` applies board-specific GPIO setup needed for key-up events, marks the remote running, and starts a polling timer if required. GPIO IRQs from core IRQ dispatch call `saa7134_input_irq()`, which invokes either GPIO scancode building or raw edge storage. Polling remotes use `saa7134_input_timer()` to periodically call `build_key()`. Close stops polling and marks the remote idle.

After I2C adapter registration, `saa7134_probe_i2c_ir()` selects board-specific `IR_i2c_init_data`, optional key callbacks, keymaps, protocol masks, polling intervals, and I2C addresses, then creates an `ir_video` I2C client. Some boards perform a preliminary read probe before instantiation.

## Dependencies

The file depends on saa7134 register/core access, rc-core APIs, raw IR event handling, I2C and `IR_i2c` infrastructure, Linux timers, interrupts, PCI identity, and board IDs/keymap constants. Core IRQ handling and hardware init call into this file.

## Integration Points

- Core `saa7134_hwinit1()` initializes GPIO remotes before IRQ enable.
- Core IRQ handling dispatches GPIO16/GPIO18 events to `saa7134_input_irq()` based on selected masks.
- Core suspend/resume closes and reopens active remotes to restore GPIO state.
- I2C registration calls `saa7134_probe_i2c_ir()` after the adapter and EEPROM are ready.
- GPIO status is read with the GPRESCAN pattern shared by other GPIO users.

## Risks

- The board switch is long and mask-heavy; incorrect masks can cause stuck keys, no key-up events, or IRQ storms.
- GPIO raw decode depends on edge interrupt polarity set by core IRQ2 mask calculation.
- I2C key functions mix GPIO prechecks and I2C reads; failure modes vary by remote chip and can return no key or `-EIO`.
- Lifetime between `rc_unregister_device()` and `rc_free_device()` must match rc-core expectations for the kernel version in use.
- The source snapshot contains apparent duplicated declarations and an extra closing brace around input finalization, which are build risks.

## Test/Build Signals

- Build should include rc-core, raw IR decoders, and I2C IR support where relevant.
- Runtime tests should cover GPIO IRQ remotes, GPIO polling remotes, raw IR remotes, and I2C remotes for at least one board in each category.
- `ir-keytable` should show the expected keymap/protocol and receive keydown/keyup events without repeats becoming stuck.
- Suspend/resume testing should confirm GPIO setup is restored in `saa7134_ir_open()`.
