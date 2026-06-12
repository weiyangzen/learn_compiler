# Research: sources/linux/drivers/hid/hid-wiimote.h

## Purpose
This header defines the shared protocol constants, state structures, module interfaces, request IDs, and synchronous command helpers used by the Wiimote core, debug, and module files.

## Important APIs/Data Structures
- Protocol flags track LEDs, rumble, accelerometer, IR mode, extension state, Motion Plus state, teardown, DRM locking, and Pro Controller calibration.
- Device, extension, and Motion Plus enums model detected hardware: generic/gen1/gen2 remotes, Balance Board, Pro Controller, Nunchuk, Classic Controller, drums, guitar, turntable, and Motion Plus pass-through modes.
- `struct wiimote_queue`, `struct wiimote_state`, and `struct wiimote_data` centralize output buffering, command synchronization, cached calibration, HID/input/LED/power objects, timer, debugfs pointer, and work items.
- `struct wiimod_ops` is the module callback ABI for probing, removing, and consuming decoded input fragments.
- `enum wiiproto_reqs` names all Wii protocol output and input report IDs used by the core and debug code.
- Inline helpers implement pending-command tests, command completion/abort, mutex acquisition, command setup, release, and interruptible/non-interruptible waits.

## Control Flow
The header itself is declarative, but its inline helpers define the synchronous-command contract. Callers hold the command mutex, set a pending command while holding `state.lock`, send a protocol request, and then wait on `state.ready`. Report handlers later match the pending command and either complete or abort it. The module tables declared here allow the core to dispatch device setup and payload delivery without knowing each module's internals.

## Dependencies
- Includes Linux completion, HID, input, LED, module, mutex, power-supply, spinlock, and timer headers.
- Declares debugfs hooks conditionally on `CONFIG_DEBUG_FS`, with no-op stubs otherwise.
- Exposes prototypes for request helpers implemented in `hid-wiimote-core.c` and operation tables implemented in `hid-wiimote-modules.c`.

## Integration Points
- Shared by `hid-wiimote-core.c`, `hid-wiimote-modules.c`, and `hid-wiimote-debug.c`.
- Encodes the stable in-driver ABI between the protocol parser and feature modules.
- The `dev_to_wii()` macro connects sysfs device callbacks back to `struct wiimote_data`.

## Risks
- Enum/table ordering is significant; mismatches between enum values and `wiimod_table[]` or `wiimod_ext_table[]` would load the wrong module.
- The inline command waiters depend on completion as the synchronization barrier and assume no later handler will touch a completed command.
- Protocol flags are bit-packed shared state, so adding flags requires avoiding overlaps and updating flag masks.

## Test/Build Signals
- Build signal: any drift between declarations and implementations in the Wiimote source files should fail at compile or link time.
- Runtime signal: command waits should return `0` only after report handlers reset `state.cmd` to `WIIPROTO_REQ_NULL`; timeouts or aborted commands return `-EIO`.
- Integration signal: debugfs stubs should let the core build both with and without `CONFIG_DEBUG_FS`.
