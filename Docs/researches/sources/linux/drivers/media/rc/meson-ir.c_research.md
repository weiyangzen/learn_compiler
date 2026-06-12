# Research: sources/linux/drivers/media/rc/meson-ir.c

## Purpose
Implements the Amlogic Meson IR receiver platform driver. Older compatible devices emit raw edge timings for software decoding, while Meson S4 can use a hardware NEC scancode decoder.

## Important APIs/Data Structures
- `struct meson_ir_protocol` encodes hardware decoder mode, bit order, repeat handling, frame length, and timing windows.
- `struct meson_ir_param` selects hardware-decoder support and the maximum regmap register per SoC family.
- `struct meson_ir` stores regmap, rc-core device, SoC parameters, and a spinlock.
- `meson_ir_irq()` dispatches either raw edge events or decoded NEC scancodes/repeats depending on `rc_dev->driver_type`.
- `meson_ir_hw_decoder_init()` programs hardware NEC timing registers and is used as the rc-core `change_protocol` callback.
- `meson_ir_sw_decoder_init()` configures raw mode, 10 us sampling, edge IRQs, and decoder enable.

## Control Flow
- Probe matches device-tree data, maps MMIO through regmap, gets an IRQ, allocates either `RC_DRIVER_IR_RAW` or `RC_DRIVER_SCANCODE`, sets keymap and protocol capabilities, registers the rc device, initializes raw mode when needed, then requests IRQ.
- In raw mode, IRQ reads pulse polarity and duration from status/register fields, scales by `MESON_RAW_TRATE`, and stores the event with timeout handling.
- In hardware mode, IRQ checks valid status, reads NEC frame data, converts bytes with `ir_nec_bytes_to_scancode()`, and reports `rc_keydown()` or `rc_repeat()`.
- Suspend disables the decoder; resume reinitializes either hardware or software mode.
- Shutdown switches hardware to NEC-like mode and default timing so a bootloader may still observe wake signals.

## Dependencies
- Platform device, OF match data, MMIO regmap, IRQ, PM, spinlock, and bitfield helpers.
- rc-core raw event, scancode reporting, NEC conversion, and keymap selection APIs.
- Device-tree `linux,rc-map-name` property for selecting a board-specific keymap.

## Integration Points
- Raw-mode devices feed rc-core software decoders and LIRC; S4 hardware mode feeds scancode events directly.
- Supported compatibles are `amlogic,meson6-ir`, `amlogic,meson8b-ir`, `amlogic,meson-gxbb-ir`, and `amlogic,meson-s4-ir`.
- The selected keymap defaults to `RC_MAP_EMPTY` unless firmware supplies `linux,rc-map-name`.

## Risks
- Hardware decoder support currently programs only NEC timing; unsupported protocol changes silently return zero unless NEC is requested.
- SoC register layouts differ, so the `max_register` and mode register choice must match the compatible.
- IRQ path holds a spinlock while doing regmap operations and rc-core event storage; changes must preserve atomic-safety assumptions.
- Shutdown behavior is power-management sensitive because it intentionally leaves hardware in a bootloader-friendly receive mode.

## Test/Build Signals
- Build coverage comes from the Meson IR platform driver and rc-core/NEC helper symbols.
- Runtime validation should exercise raw receiving on older compatibles, NEC scancode/repeat reporting on S4, protocol changes, suspend/resume, and shutdown wake behavior.
- Device-tree tests should validate MMIO, IRQ, compatible data, and optional keymap property.
