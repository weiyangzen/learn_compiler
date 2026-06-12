# Research: sources/linux/drivers/hid/hid-steam.c

## Purpose

`hid-steam.c` supports wired Steam Controller, wireless Steam Controller receivers, and Steam Deck controller HID interfaces. It creates kernel input devices for controller and Deck motion-sensor data, manages lizard-mode mouse/keyboard emulation, forwards hidraw access through a layered client HID device, handles wireless connection and battery reports, and sends haptic/rumble commands.

## Important APIs/Data Structures

- `struct steam_device` stores the physical HID device, layered client HID, RCU-protected input/sensor/battery pointers, locks, work items, serial number, connection state, lizard/gamepad mode state, rumble state, and sensor timestamp.
- Command/setting enums define feature-report protocol IDs for settings, haptics, wireless state, serial reads, and controller report types.
- `steam_send_report()`, `steam_recv_report()`, `steam_write_settings()`, and `steam_get_serial()` implement feature-report protocol access.
- `steam_input_register()`, `steam_sensors_register()`, and matching unregister helpers create evdev devices.
- `steam_create_client_hid()` and `steam_client_ll_driver` create the layered hidraw-facing HID device.
- `steam_raw_event()` decodes 64-byte controller, Deck, wireless, and battery reports.
- The `lizard_mode` module parameter updates all registered devices through `steam_param_set_lizard_mode()`.

## Control Flow

Probe first parses the descriptor. A recursive probe for the layered client HID group starts only hidraw. Non-Valve emulation interfaces are passed through with default HID handling. The real controller interface allocates `struct steam_device`, initializes work items and locks, starts HID without hidraw, opens the hardware, and either requests wireless connection status or immediately registers a wired device. Registration gets or synthesizes the serial number, optionally registers a battery for wireless devices, adds the device to the global list, sets lizard mode if no hidraw client is open, and registers input and Deck sensor devices. Probe then creates the client HID device so user-space clients can use hidraw.

Raw events are 64-byte protocol packets. Controller-state packets report buttons, pads, joystick, and triggers unless a hidraw client is open. Deck-state packets also update motion sensors and can toggle gamepad mode after a delayed options-button hold. Wireless packets schedule connect/disconnect work. Status packets update battery voltage/capacity or infer connection. Hidraw client open/close increments `client_opened` and schedules work that removes kernel input devices while a user-space client owns the controller, then recreates them when it closes. Remove destroys the client HID, cancels work, closes/stops HID, and unregisters input/sensor/battery state.

## Dependencies

The driver depends on HID core, input, workqueues, RCU, mutex/spinlock synchronization, power_supply, delayed work, force feedback under `CONFIG_STEAM_FF`, and Valve IDs from `hid-ids.h`.

## Integration Points

It integrates with evdev for controller buttons/axes and Deck sensors, power_supply for wireless battery state, hidraw through a layered HID client, and module parameters for lizard-mode policy. It deliberately avoids exposing hidraw on the real interface so it can arbitrate between kernel input and user-space Steam clients.

## Risks

The feature-report protocol is magic-value heavy and hardware-specific. Layered hidraw recursion depends on `HID_GROUP_STEAM` being recognized correctly. Workqueue and RCU ordering is critical when input devices are removed while raw events are arriving. Lizard-mode switching interacts with user-space clients and Deck gamepad mode, so mode state can surprise users if transitions race. In this source snapshot, `steam_send_report()` appears to declare `int ret` twice and `steam_remove()` includes an apparent stray brace, both of which are build-risk signals if this exact file is compiled.

## Test/Build Signals

Build signals include successful compilation with and without `CONFIG_STEAM_FF`, registration of `hid-steam`, and absence of duplicate-declaration or brace errors. Runtime signals include wired controller registration, wireless receiver connect/disconnect work, stable layered hidraw behavior, input devices disappearing while a hidraw client is open and returning afterward, lizard-mode toggling through the module parameter, Deck sensor events with timestamps, battery voltage/capacity updates, and haptic/rumble commands succeeding.
