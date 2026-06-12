# Research: sources/linux/drivers/media/common/siano/smscoreapi.c

## Purpose
`smscoreapi.c` implements the Siano MDTV core bus/client abstraction. It registers physical devices, allocates the shared DMA/common buffer pool, loads firmware, switches device modes, dispatches incoming SMS protocol messages to registered clients, and provides shared GPIO, IR, board, and hotplug services for higher layers such as `smsdvb-main.c`.

## Important APIs/Data Structures
The exported API includes `smscore_register_device()`, `smscore_start_device()`, `smscore_unregister_device()`, `smscore_register_hotplug()`, `smscore_register_client()`, `smsclient_sendrequest()`, `smscore_onresponse()`, `smscore_getbuffer()`, `smscore_putbuffer()`, mode accessors, board-id accessors, and GPIO helpers. Local structures include `smscore_device_notifyee_t` for hotplug callbacks, `smscore_idlist_t` for message routing keys, `smscore_client_t` for client callbacks, and a registry entry that remembers per-devpath mode/type. The file also owns the `siano_msgs[]` message-name table used by `smscore_translate_msg()`.

## Control Flow
Module init initializes global notifyee, device, and registry lists. A bus driver calls `smscore_register_device()`, which allocates `smscore_device_t`, initializes locks/completions/waitqueues, allocates a common buffer area, creates `smscore_buffer_t` descriptors, records transport callbacks, and adds the device to the global list. `smscore_start_device()` detects/configures the board, initializes IR if enabled, sets/loads the selected firmware mode, and notifies hotplug consumers. Incoming transport buffers enter `smscore_onresponse()`, which looks up a client by message type/destination id; if none consumes the message, core completions and side effects handle version, firmware download, GPIO, resume, IR sample, and miscellaneous responses before returning the buffer to the pool.

## Dependencies
The implementation depends on Linux module, firmware, DMA, list, mutex/spinlock, completion, waitqueue, delay, and device APIs. It includes `smscoreapi.h` for the protocol/data contract, `sms-cards.h` for board-specific setup, firmware names, LED/LNA/power events, and `smsir.h` for IR event routing. Transport-specific drivers supply callbacks through `smsdevice_params_t`, so this file does not directly know whether the device is USB, SDIO, or another bus beyond flags and allocation choices.

## Integration Points
Physical Siano bus drivers register `smsdevice_params_t` and call `smscore_onresponse()` when packets arrive. DVB support registers a hotplug callback and a core client, then uses `smsclient_sendrequest()` for tune, statistics, and PID-filter commands. Board support is integrated through `sms_board_setup()`, `sms_board_event()`, `sms_board_load_modules()`, LED feedback, and GPIO/LNA helpers. Firmware integration uses `request_firmware()` and device-specific preload/postload callbacks before sending SMS download/validity/trigger messages.

## Risks
Several request/response paths use shared completions on `smscore_device_t`, so overlapping same-type operations can race. `smscore_gpio_get_level()` explicitly notes a race between concurrent GPIO reads and the shared `gpio_get_res` field. Message routing depends on id/type registration discipline; a misregistered client can starve another client or leave core fallback handling to consume a buffer. Firmware loading, mode detection, and endian handling are tightly coupled to SMS protocol layout and must preserve alignment via `SMS_ALIGN_ADDRESS()`.

## Test/Build Signals
This file builds as the Siano core module and exports symbols used by companion Siano modules. Useful build signals are successful compilation with `CONFIG_SMS_SIANO_MDTV`, firmware name consistency with `smscoreapi.h`, and no unresolved exports for board, IR, or transport callbacks. Runtime signals include hotplug callback invocation, firmware version responses completing `version_ex_done`, successful mode transitions, stable buffer recycling, and expected DVB client registration after `smscore_start_device()`.
