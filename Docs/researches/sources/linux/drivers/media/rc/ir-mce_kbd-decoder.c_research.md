# Research: sources/linux/drivers/media/rc/ir-mce_kbd-decoder.c

## Purpose
This file decodes and encodes the Microsoft MCIR-2 keyboard/mouse IR protocol used by the MCE remote keyboard. It maps decoded data to Linux keyboard, mouse, lirc scancode, and MSC_SCAN events.

## Important APIs/Data Structures
The handler is `mce_kbd_handler`. Key functions are `ir_mce_kbd_decode()`, `ir_mce_kbd_process_keyboard_data()`, `ir_mce_kbd_process_mouse_data()`, `mce_kbd_rx_timeout()`, `ir_mce_kbd_register()`, `ir_mce_kbd_unregister()`, and `ir_mce_kbd_encode()`. `kbd_keycodes[256]` maps HID-like key indexes to Linux input keycodes. State lives in `dev->raw->mce_kbd`.

## Control Flow
The state machine detects the MCIR-2 prefix, reads five header bits to choose keyboard or mouse mode, then reads 32 or 29 body bits. Keyboard data updates modifier keys, up to two active keys, and uses a timeout timer to release stuck keys. Mouse data reports relative X/Y and buttons. Both paths emit lirc scancode events and input sync. Encoding prepends the proper header and uses Manchester generation.

## Dependencies
It depends on rc-core private raw state, input subsystem key/relative reporting, timers, spinlocks, lirc scancode events, and Manchester raw generation.

## Integration Points
The handler registers `RC_PROTO_BIT_MCIR2_KBD` and `RC_PROTO_BIT_MCIR2_MSE`; raw rc devices invoke it when those protocols are enabled. It complements the RC6 decoder because keyboard media keys are standard RC6 and handled elsewhere.

## Risks
Keyboard release behavior is timer-based, so timeout miscalculation can leave keys stuck or release them too early. The shared input device receives keyboard and mouse events, and the keylock protects only part of that lifecycle. Unknown headers are rejected.

## Test/Build Signals
Validation should include keyboard press/release frames, modifier masks, two-key rollover behavior, timeout release, mouse movement/buttons, lirc scancode emission, and encode/decode round trips.
