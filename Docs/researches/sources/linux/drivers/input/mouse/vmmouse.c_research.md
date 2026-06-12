# Research: sources/linux/drivers/input/mouse/vmmouse.c

## Purpose

This file implements the virtual PS/2 mouse protocol used by VMware and QEMU hypervisors. It probes hypervisor support, enables the vmmouse absolute-pointer channel, creates a companion absolute input device, and routes hypervisor motion/button packets between absolute and relative devices.

## Important APIs/Data Structures

- Public psmouse entry points are `vmmouse_detect()` and `vmmouse_init()`.
- `struct vmmouse_data` stores the absolute input device plus generated physical/name strings.
- Hypervisor commands include absolute pointer data/status/command/restrict operations and subcommands for enable, disable, relative request, and absolute request.
- `vmmouse_report_events()` drains the hypervisor queue and emits ABS_X/ABS_Y, REL_X/REL_Y, REL_WHEEL, and button events.
- Callback helpers `vmmouse_process_byte()`, `vmmouse_disable()`, `vmmouse_enable()`, `vmmouse_reset()`, `vmmouse_disconnect()`, and `vmmouse_reconnect()` integrate with psmouse lifecycle.

## Control Flow

- Detection first checks `x86_hyper_type` against VMware/KVM, then uses VMware hypercalls to verify the hypervisor magic/version and sets psmouse vendor/name/model when requested.
- Initialization resets the PS/2 device, enables the absolute-pointer channel, allocates private state and an extra input device, configures absolute axes/buttons, registers the absolute device, adds wheel support to the relative psmouse device, and installs psmouse callbacks.
- The PS/2 protocol handler validates the first bytes of a standard packet; once a packet indicates vmmouse data, it drains the hypervisor queue.
- Queue entries can be relative or absolute. Relative packets report on the psmouse input device; absolute packets report on the companion absolute device. Wheel events are forced to the relative device.
- Disconnect and cleanup disable vmmouse mode, reset PS/2 state, unregister the absolute device, and free private data.

## Dependencies

- Depends on x86 hypervisor detection, VMware hypercall helpers, psmouse/libps2, serio, input core, and memory allocation.
- The protocol is only meaningful when `x86_hyper_type` matches a supported hypervisor and VMware hypercall version checks succeed.
- Uses `VMMOUSE_PSNAME` from `vmmouse.h` for device naming.

## Integration Points

- Integrated into psmouse protocol probing via `vmmouse_detect()` and `vmmouse_init()`.
- Creates two input surfaces: the existing relative PS/2 input device and a newly registered absolute input device.
- Uses psmouse reconnect/cleanup hooks to re-enable or disable the hypervisor channel across suspend, reconnect, and teardown.

## Risks

- Hypercall queue-length validation is critical; malformed lengths or hypervisor errors cause `PSMOUSE_BAD_DATA` and eventual reconnect attempts.
- Button state can be split across absolute and relative devices, so `vmmouse_report_button()` preserves the currently pressed device to avoid stuck buttons.
- Initialization has multiple allocation/registration failure paths; cleanup must avoid leaking the absolute input device or leaving vmmouse mode enabled.
- The code is x86/hypervisor-specific and should not be treated as a generic PS/2 extension.

## Test/Build Signals

- Build signal: x86 hypervisor and VMware hypercall symbols resolve with psmouse enabled.
- Probe signal: `vmmouse_detect()` returns 0 only on supported hypervisors with valid magic/version response.
- Runtime signal: absolute motion appears on the companion input device, relative packets and wheel events appear on the psmouse device, and buttons do not stick when switching modes.
- Reconnect signal: suspend/resume or psmouse reconnect successfully disables and re-enables the hypervisor channel.
