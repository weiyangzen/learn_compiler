# Research: sources/linux/drivers/media/common/siano/smsir.c

## Purpose
`smsir.c` connects Siano firmware IR sample indications to the Linux rc-core raw IR subsystem. It allocates and registers an `rc_dev`, names it from the board, and converts firmware sample durations into `ir_raw_event` entries.

## Important APIs/Data Structures
The public functions are `sms_ir_init()`, `sms_ir_exit()`, and `sms_ir_event()`. They operate on `coredev->ir`, a `struct ir_t` embedded in `smscore_device_t`, and use `struct rc_dev` plus `struct ir_raw_event` from rc-core. Board metadata supplies the display name and keymap via `sms_get_board(board_id)->name` and `rc_codes`.

## Control Flow
`sms_ir_init()` allocates an `RC_DRIVER_IR_RAW` device, fills name/phys/parent/protocol/keymap/driver fields, registers it with rc-core, and stores it in `coredev->ir.dev`. `smscoreapi.c` later handles `MSG_SMS_IR_SAMPLES_IND` by calling `sms_ir_event()`, which treats the payload as signed 32-bit samples: absolute value becomes duration, sign controls pulse/space, and the batch is submitted to rc-core. `sms_ir_exit()` unregisters and frees the rc device during core device cleanup.

## Dependencies
The file depends on `smscoreapi.h`, `smsir.h`, `sms-cards.h`, Linux input types, and media rc-core APIs. It is compiled when `CONFIG_SMS_SIANO_RC` enables the real declarations in `smsir.h`.

## Integration Points
The core initializes IR during device startup and routes firmware sample indications to this file. Board definitions provide keymaps and user-visible device names. The rc-core integration exposes decoded key events to the input subsystem while leaving protocol decoding to rc-core raw decoders.

## Risks
`sms_ir_exit()` assumes `coredev->ir.dev` is valid; callers must only invoke it after successful init or guard appropriately. Sample payload length is trusted apart from `len >> 2`, so malformed firmware messages with non-multiple-of-four lengths lose trailing bytes. The pulse polarity convention depends on firmware using nonpositive values for pulses.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_SMS_SIANO_RC` enabled and stubbed no-op behavior when disabled through `smsir.h`. Runtime signals include an rc-core device named `SMS IR (...)`, raw IR events reaching rc-core after firmware indications, board keymap selection, and clean unregister on device removal.
