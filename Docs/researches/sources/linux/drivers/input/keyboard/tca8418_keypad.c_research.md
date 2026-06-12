# Research: sources/linux/drivers/input/keyboard/tca8418_keypad.c

## Purpose

This file implements the I2C input driver for the TI TCA8418 keypad/GPIO expander in keypad mode. It configures rows and columns, drains the key event FIFO, and reports matrix key events.

## Important APIs/Data Structures

- `struct tca8418_keypad` stores the I2C client, input device, and row-shift used for matrix scan-code calculation.
- `tca8418_write_byte()` and `tca8418_read_byte()` wrap SMBus byte register access.
- `tca8418_configure()` programs keypad/GPIO selection, debounce, and interrupt enable registers.
- `tca8418_read_keypad()` drains `REG_KEY_EVENT_A` until the FIFO is empty.
- `tca8418_irq_handler()` handles interrupt status, overflow warning, FIFO drain, and interrupt clearing.

## Control Flow

Probe validates SMBus byte support, parses generic matrix dimensions, enforces the 8x10 hardware limits, allocates state, reads `REG_KEY_LCK_EC` as a presence check, allocates input, builds the keymap, configures optional autorepeat, requests a shared threaded IRQ, programs keypad mode, and registers the input device. On IRQ, the driver reads `REG_INT_STAT`, ignores empty status, warns on overflow, drains key events when key interrupt is set, and clears all interrupt bits.

## Dependencies

The driver depends on I2C SMBus byte operations, an IRQ, firmware matrix-keypad properties, Linux input core, and the TCA8418 register/FIFO encoding.

## Integration Points

It binds to I2C ID `tca8418` and OF compatible `ti,tca8418`. Firmware supplies `keypad,num-rows`, `keypad,num-columns`, `linux,keymap`, and optional `keypad,autorepeat`.

## Risks

FIFO overflow is only logged, so lost key transitions are possible. Event code conversion uses the chip's one-based row/column encoding and is sensitive to off-by-one mistakes. The IRQ is requested with `IRQF_SHARED`, so returning `IRQ_NONE` on empty status matters.

## Test/Build Signals

Signals include successful key-lock register read, keymap creation, keypad configuration writes, shared IRQ handling, overflow warnings under stress, and correct EV_MSC plus key events for row/column FIFO entries.
