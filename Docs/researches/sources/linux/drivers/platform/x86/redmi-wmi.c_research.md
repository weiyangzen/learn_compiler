# Research: sources/linux/drivers/platform/x86/redmi-wmi.c

## Purpose
This WMI driver handles Xiaomi RedmiBook keyboard events exposed by the Redmibook WMI event GUID. It translates firmware payloads to Linux input key events and suppresses events that are handled elsewhere or are only state notifications.

## Important APIs/Data Structures
`redmi_wmi_keymap` maps 32-bit WMI payloads to sparse-keymap entries including screenshot, app launcher, config, display mode, refresh-rate toggle, assistant, vendor, and F13-F17 keys. `struct redmi_wmi` holds the input device and a mutex protecting event reporting.

## Control Flow
`redmi_wmi_probe()` allocates managed state, initializes the mutex, allocates an input device named `Redmibook WMI keys`, installs the sparse keymap, and registers the input device. `redmi_wmi_notify()` validates a 32-byte ACPI buffer, reads the first little-endian dword as payload, looks up the keymap entry, applies an AI-key press/release quirk, and reports the event under lock.

## Dependencies
The file depends on the WMI bus, ACPI object format, input sparse-keymap, mutex helpers, and unaligned little-endian access.

## Integration Points
The `wmi_driver` binds to GUID `46C93E13-EE9B-4262-8488-563BCA757FEF`, allows multiple devices with `no_singleton`, and sets `min_event_size = 32`. Userspace consumes standard input key events; ignored entries prevent duplicate or non-actionable firmware state events.

## Risks
Unknown payloads are debug-logged and dropped. The AI key has separate payloads for positions and uses bit 8 as value, so incorrect masking would produce stuck key state. Any firmware event shorter than 32 bytes is rejected.

## Test/Build Signals
Build requires WMI and input support. Runtime signals include successful WMI binding, an input device named `Redmibook WMI keys`, and expected key events from WMI notifications on supported RedmiBook systems.
