# Research: sources/linux/drivers/hid/hid-elo.c

## Purpose
This driver supports ELO USB touchscreen 4000/4500 devices. It corrects input capabilities so userspace treats the device as a touchscreen, parses raw ELO touch packets into input events, and optionally runs a periodic SmartSet diagnostics workaround for broken firmware.

## Important APIs/Data Structures
- `struct elo_priv` stores the USB device, delayed workaround work item, and eight-byte SmartSet command/response buffer.
- `wq` is a single-threaded workqueue used for periodic firmware workaround commands.
- Module parameter `use_fw_quirk` enables or disables the periodic workaround.
- `elo_input_configured()` removes `BTN_LEFT`, adds `BTN_TOUCH`, and configures `ABS_PRESSURE`.
- `elo_process_data()` decodes X, Y, pressure, touch-down, and touch-up state from raw ELO packets.
- `elo_smartset_send_get()` and `elo_flush_smartset_responses()` send vendor USB control messages for SmartSet.
- `elo_broken_firmware()` detects firmware level `0x010d` except for specific IBM 4820 monitor sibling-device combinations.

## Control Flow
Module initialization creates the single-threaded `elousb` workqueue and registers the HID driver. `elo_probe()` rejects non-USB HID devices, allocates state, initializes delayed work, stores the USB device, parses HID, starts hardware, and queues the periodic workaround if `elo_broken_firmware()` returns true.

Generic HID input configuration is adjusted in `elo_input_configured()`. Raw reports are handled in `elo_raw_event()`: for report ID zero, packets beginning with the mandatory `'T'` marker are consumed by `elo_process_data()` and not passed further. The parser reports X/Y, pressure only when the pressure-valid bit is set, touch down when status bits `0x03` are present, touch up when bit `0x04` is set, and syncs events.

The workaround work function flushes pending SmartSet responses, sends a diagnostics command, reads its result, optionally reads an acknowledgment if the first response was not `'A'`, flushes again, and requeues itself after `ELO_PERIODIC_READ_INTERVAL`. Removal stops HID, cancels delayed work, and frees state. Module exit unregisters the driver and destroys the workqueue.

## Dependencies
- Linux HID core for raw-event and input-configured callbacks.
- Linux input core for touchscreen key and ABS event reporting.
- Linux USB control-message APIs, USB descriptor access, hub child iteration, and USB interface conversion.
- Linux workqueue APIs for periodic firmware workaround execution.
- `hid-ids.h` for ELO vendor and product IDs.

## Integration Points
- Registers HID driver `elo` for ELO USB product IDs `0x0009` and `0x0030`.
- Uses generic HID input setup but modifies capabilities after input configuration.
- Consumes ELO raw packets before generic handling when the packet marker is recognized.
- Sends vendor-specific USB control messages directly to the underlying USB device for SmartSet firmware management.

## Risks
- `elo_raw_event()` assumes packet fields are present but does not independently validate `size` before indexing through `data[7]`.
- The periodic workaround reschedules itself even after SmartSet errors; persistent USB failures can create repeated logs until removal.
- `elo_broken_firmware()` assumes the USB parent hub pointer and sibling descriptors are valid for the matched topology.
- Input sync is called in both touch-down branches and at the end, which preserves existing behavior but can produce multiple syncs per packet.
- The workaround uses a shared buffer inside `elo_priv`; future concurrent work or command paths would need locking.

## Test/Build Signals
- Build requires HID, USB, input, and workqueue APIs.
- Module load should create the workqueue before driver registration and destroy it on registration failure or module exit.
- Runtime validation should use ELO packets to confirm X/Y, pressure, touch down, and touch up evdev events.
- Firmware-workaround validation should cover firmware `0x010d`, the IBM 4820 sibling exception, `use_fw_quirk=false`, command failures, and hot-unplug while delayed work is pending.
