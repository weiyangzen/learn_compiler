# Research: sources/linux/drivers/media/pci/cx88/cx88-input.c

## Purpose
`cx88-input.c` provides remote-control input support for cx88 boards. It handles GPIO-polled scancode remotes, raw IR sampling through the cx88 IR sample interrupt, and selected I2C-attached IR receivers.

## Important APIs/Data Structures
- `struct cx88_IR` stores the cx88 core, `rc_dev`, user count, timer, GPIO register address, masks, polling interval, and raw sampling flag/address.
- Exported functions are `cx88_ir_init()`, `cx88_ir_fini()`, `cx88_ir_irq()`, `cx88_ir_start()`, `cx88_ir_stop()`, and `cx88_i2c_init_ir()`.
- `rc_dev` from rc-core is configured either as `RC_DRIVER_IR_RAW` for sampled IR or `RC_DRIVER_SCANCODE` for GPIO scancodes.
- Board-specific keymaps use `RC_MAP_*` constants and protocol masks such as `RC_PROTO_BIT_NECX`.

## Control Flow
`cx88_ir_init()` allocates a private IR state and rc-core device, selects board-specific GPIO masks, polling periods, keymaps, and sampling modes, then registers the rc device. Opening the rc device increments `users` and starts either an hrtimer poll loop or raw sampling hardware; closing decrements users and stops hardware when the last user exits. GPIO polling calls `cx88_ir_handle_key()`, which normalizes board-specific GPIO layouts, extracts scancodes, and emits rc-core keydown/keyup events. Raw sampling interrupts call `cx88_ir_irq()`, translate `MO_SAMPLE_IO` pulse/space bits into `ir_raw_event`s, and push them to rc-core. `cx88_i2c_init_ir()` probes known I2C IR receiver addresses with SMBus reads and instantiates an `ir_video` or Hauppauge Z8F0811 client.

## Dependencies
The file depends on `cx88.h` for board IDs, register access, `core->ir`, `core->pci_irqmask`, and `core->init_data`; rc-core for key event and raw event APIs; Linux hrtimers; and I2C SMBus helpers for external receivers.

## Integration Points
`cx88-video.c` starts/stops IR around device suspend/resume and finalization. `cx88_core_irq()` can route `PCI_INT_IR_SMPINT` to `cx88_ir_irq()`. I2C IR setup relies on the primary adapter from `cx88-i2c.c`. Board tables in other cx88 files determine which `boardnr` branches are reachable.

## Risks
The behavior matrix is heavily board-specific; incorrect GPIO masks or keyup polarity produce stuck keys or repeated events. Raw sampling updates `core->pci_irqmask`, so interrupt-mask ordering must stay coherent with shared PCI IRQ handling. `users` is a simple counter without local locking and assumes rc-core open/close serialization. The I2C probing loop intentionally avoids quick writes, but read probing can still collide with non-IR devices if address assumptions are wrong.

## Test/Build Signals
Compile coverage requires rc-core and cx88 input support. Runtime signals include rc device registration with names like `cx88 IR (...)`, decoded key events via evtest/ir-keytable, raw IR decode for sampled boards, and I2C client creation for external receivers. Regressions often show as missing `/dev/input/event*`, no `ir-keytable` protocol data, or repeated keydown without keyup.
