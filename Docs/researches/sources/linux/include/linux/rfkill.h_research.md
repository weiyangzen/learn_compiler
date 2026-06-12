# Research: sources/linux/include/linux/rfkill.h

## Purpose
This header defines the in-kernel rfkill API for radio transmitters. It lets drivers allocate/register rfkill switches, report hardware and software block state, implement block/poll/query callbacks, and optionally integrate radio LEDs.

## Important APIs/data structures
The header imports UAPI rfkill definitions, remaps user state names to prevent direct kernel use of UAPI state constants, and defines opaque `struct rfkill`. `struct rfkill_ops` contains optional `poll` and `query` callbacks plus required `set_block`. Public APIs include `rfkill_alloc`, `rfkill_register`, polling pause/resume, unregister/destroy, hardware/software state setters, persistent initial software state, state query helpers, type lookup, and optional LED trigger helpers.

## Control flow
Drivers allocate an rfkill object with callbacks and private data, initialize persistent state if needed, register after the device can service callbacks, and then update hardware/software state as events arrive. The core may call `set_block` to enforce user-requested block state and may call `poll` or `query` depending on driver configuration.

## Dependencies
The header depends on UAPI rfkill types, kernel/list/mutex/LED/error helpers, and `CONFIG_RFKILL`, `CONFIG_RFKILL_MODULE`, and `CONFIG_RFKILL_LEDS` for real implementations versus stubs.

## Integration points
It integrates wireless, Bluetooth, WWAN, GPS, NFC, and platform radio-toggle drivers with the rfkill core, userspace rfkill ABI, input/platform events, suspend/resume state reporting, and LED triggers.

## Risks
`set_block` must ignore software unblock when hardware-blocked. Drivers must be ready for callbacks before registration and remain ready until unregister returns. Disabled rfkill stubs return `ERR_PTR(-ENODEV)` and special-case registration, so callers need correct error handling.

## Test/build signals
Build signals include radio drivers compiling with rfkill enabled, modular, and disabled. Runtime signals include rfkill device registration, userspace block/unblock events, hardware-switch event propagation, persistent software state handling across suspend, and LED trigger behavior when configured.
