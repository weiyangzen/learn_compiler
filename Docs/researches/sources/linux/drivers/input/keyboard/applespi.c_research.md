# Research: sources/linux/drivers/input/keyboard/applespi.c

## Purpose
This driver binds Apple MacBook/MacBook Pro SPI keyboard and touchpad devices exposed through ACPI ID `APP000D`. It turns proprietary 256-byte SPI packets plus ACPI GPE notifications into two Linux input devices: `Apple SPI Keyboard` and, after touchpad-info discovery, `Apple SPI Touchpad`; it also exposes keyboard backlight control, Caps Lock LED control, EFI brightness persistence, and debugfs touchpad-dimension diagnostics.

## Important APIs/Data Structures
- `struct applespi_data`: central per-device state containing SPI buffers/messages, input devices, ACPI handles/GPE, command queue flags, LED/backlight state, multitouch slot state, work item, and debugfs fields.
- Wire protocol structs `struct spi_packet`, `struct message`, `struct keyboard_protocol`, `struct touchpad_protocol`, `struct tp_finger`, and command payload structs model packet framing, CRCs, keyboard rollover data, finger reports, touchpad info, multitouch init, Caps Lock LED, and backlight commands.
- Key translation tables `applespi_scancodes`, `applespi_controlcodes`, `applespi_fn_codes`, `apple_iso_keyboard`, and `applespi_tp_models` define HID usage mapping, modifier mapping, Fn-mode remaps, ISO swaps, and model-specific touchpad bounds.
- Public kernel APIs used include SPI async transfers, ACPI method/GPE APIs, input core, input multitouch helpers, LED class, debugfs, EFI runtime variables, CRC16, workqueues, wait queues, and tracepoints from `applespi_trace.h`.

## Control Flow
Probe rejects devices already using the USB interface, allocates `applespi_data` and packet buffers, builds read/write `spi_message`s, resolves ACPI `SIEN`/`SIST`, enables the SPI interface, registers the keyboard input device, installs/enables the ACPI GPE handler, queues initial touchpad-info/multitouch commands, enables wakeup, registers keyboard backlight, and creates debugfs files.

The GPE handler `applespi_notify()` queues an async SPI read unless suspended. `applespi_async_read_complete()` validates transfer status, calls `applespi_got_data()`, and finishes the GPE. `applespi_got_data()` verifies packet CRC, reassembles up to two packets, verifies message CRC/length, dispatches keyboard messages to `applespi_handle_keyboard_event()`, touchpad messages to `report_tp_state()`, and write responses to `applespi_handle_cmd_response()`.

Outgoing commands are serialized under `cmd_msg_lock` by `applespi_send_cmd_msg()`. It prioritizes touchpad-info init, multitouch mode init, Caps Lock LED changes, then backlight changes, stamps counters/CRCs, queues an async write, and waits for a write response or timeout before sending the next command.

## Dependencies
- Local headers `applespi.h` and `applespi_trace.h`.
- ACPI methods/properties: `UIST`, `SIEN`, `SIST`, `_GPE`, `spiCSDelay`, `resetA2RUsec`, and `resetRecUsec`.
- Kernel subsystems: SPI, input, multitouch, LED class, ACPI GPE, EFI variables, debugfs, workqueues, CRC16, and PM sleep hooks.

## Integration Points
- Registers a `spi_driver` named `applespi` with ACPI match `APP000D`.
- Emits input events for keyboard keys, modifiers, Fn-derived media keys, Caps Lock LED callbacks, multitouch ABS events, and `BTN_LEFT`.
- Exposes LED class device `spi::kbd_backlight` with default trigger `kbd-backlight`.
- Uses trace events for command/write/read/CRC/GPE diagnostics and debugfs files `applespi/enable_tp_dim` and `applespi/tp_dim`.
- Stores/restores keyboard backlight level via EFI variable `KeyboardBacklightLevel`.

## Risks
- The protocol is reverse-engineered and relies on fixed packet sizes, type constants, CRC placement, and model tables; unknown models fall back to MB8 dimensions.
- Concurrency is delicate: GPE callbacks, SPI completions, command queue state, suspend/remove drain paths, and deferred touchpad registration share state.
- Multi-packet validation caps messages at two packets, so future hardware reporting larger messages would be dropped.
- Fn remapping mutates the incoming keyboard protocol struct in place; bad module parameters can affect modifier semantics.
- `applespi_verify_crc()` traces bad CRCs with a `READ` argument spelling that depends on macro visibility from the trace headers and may be fragile if trace definitions change.

## Test/Build Signals
- Build coverage needs `CONFIG_SPI`, `CONFIG_ACPI`, input, multitouch, LED class, EFI, debugfs, and tracepoint support consistent with this driver.
- Useful runtime signals include successful registration of the keyboard input device, later registration of `Apple SPI Touchpad`, GPE read traffic, `modeswitch done.`, absence of CRC/length warnings, and LED/backlight class-device availability.
- Suspend/resume testing should verify Caps Lock shutdown, GPE disable/enable, command/read drain completion, multitouch re-init, and EFI backlight persistence.
