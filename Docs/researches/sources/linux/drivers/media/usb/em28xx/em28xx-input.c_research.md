# Research: sources/linux/drivers/media/usb/em28xx/em28xx-input.c

## Purpose

This file implements the em28xx input extension. It supports remote-control polling from internal bridge IR registers or external I2C IR chips, protocol switching for RC5/NEC/RC6 modes, snapshot-button input devices, and board-defined button polling that can also toggle illumination LEDs.

## Important APIs/Data Structures

- `struct em28xx_IR` tracks the parent device, `rc_dev`, physical path, delayed work, polling interval, protocol state, optional I2C client, and key-read callbacks.
- `struct em28xx_ir_poll_result` carries protocol, scancode, toggle bit, and read count from internal IR polling.
- I2C key readers include `em28xx_get_key_terratec()`, `em28xx_get_key_em_haup()`, `em28xx_get_key_pinnacle_usb_grey()`, and `em28xx_get_key_winfast_usbii_deluxe()`.
- Internal key readers include `default_polling_getkey()` and `em2874_polling_getkey()`.
- `em28xx_ir_init()`, `em28xx_ir_fini()`, `em28xx_ir_suspend()`, and `em28xx_ir_resume()` are exposed through the `EM28XX_RC` extension.

## Control Flow

Module initialization registers `rc_ops` with the em28xx extension framework. Device initialization skips audio-only interfaces, takes a parent device reference, initializes delayed button work, starts board button polling if configured, and then decides whether IR support comes from an external I2C chip or internal bridge registers.

For external IR, `em28xx_probe_i2c_ir()` quick-probes a small address list and the board model selects the scancode map and key-read function. For internal IR, the bridge chip ID selects the polling reader and allowed protocols, and `em28xx_ir_change_protocol()` programs XCLK and, on EM2874-family bridges, the IR config register.

Opening the rc device schedules `em28xx_ir_work()`. Each work run polls either the external I2C device or internal registers, emits `rc_keydown()` when a new key is detected, and reschedules itself. Closing the rc device cancels the delayed work.

Button handling is separate from rc-core: `em28xx_query_buttons()` reads board-defined registers, detects newly pressed buttons, clears latched bits when needed, emits a snapshot `KEY_CAMERA` press/release, or toggles an illumination LED.

## Dependencies

- Shared device, board, LED, button, and register definitions come from `em28xx.h` and `em28xx-reg.h`.
- Linux input and rc-core APIs provide `input_dev`, `rc_dev`, `rc_allocate_device()`, `rc_register_device()`, `rc_keydown()`, and keymap names.
- I2C helpers probe and poll external IR chips through `i2c_probe_func_quick_read()`, `i2c_master_recv()`, and `i2c_transfer()`.
- USB helper `usb_make_path()` and bridge register accessors build input physical paths and read/write IR/button registers.

## Integration Points

- Registers as the `EM28XX_RC` extension and shares the em28xx parent lifetime through `kref_get()`/`kref_put()`.
- Uses board metadata from `em28xx_boards[]`: `has_ir_i2c`, `ir_codes`, `buttons`, and LED definitions.
- Calls `em28xx_find_led()` and `em28xx_toggle_reg_bits()` for illumination-button behavior.
- Suspends and resumes by canceling and rescheduling delayed work rather than unregistering input devices.

## Risks

- Some I2C key readers depend on board-specific byte order and experimentally derived scancode mappings.
- `em28xx_i2c_ir_handle_key()` stores scancode in a static local variable, so behavior must be considered carefully if multiple devices poll concurrently.
- Button polling must cancel delayed work before freeing input devices; otherwise queued work could access stale `struct em28xx` state.
- Protocol switching mutates `dev->board.xclk`, so it interacts with other XCLK users such as audio and decoder setup.
- Initialization has a path where no IR support returns success without registering rc-core, while cleanup must still handle button polling and reference counts correctly.

## Test/Build Signals

- Build success depends on rc-core, input, USB input helpers, and em28xx extension symbols.
- Runtime success logs "Input extension successfully initialized" and creates an rc input device with the board keymap.
- Snapshot-button support should create an input device named `em28xx snapshot button` and emit `KEY_CAMERA`.
- Protocol changes should be observable by rc-core users and by register writes to `EM28XX_R0F_XCLK` or `EM2874_R50_IR_CONFIG`.
- Failure signals include I2C probe failures, unsupported chip IDs or board models returning `-ENODEV`, and `ir->get_key*()` debug failures.
