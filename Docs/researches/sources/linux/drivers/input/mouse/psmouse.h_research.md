# Research: sources/linux/drivers/input/mouse/psmouse.h

## Purpose

`psmouse.h` defines the core private API shared by the PS/2 mouse driver and its protocol extensions. It provides command constants, protocol/state enums, the central `struct psmouse`, protocol registration shape, sysfs attribute helpers, logging macros, common helper declarations, and optional SMBus companion declarations.

## Important APIs/Data Structures

- PS/2 command and response constants include reset, enable/disable, set rate/resolution/scale, poll, get ID/info, ACK/NAK/BAT.
- `enum psmouse_state`, `psmouse_ret_t`, `enum psmouse_scale`, and `enum psmouse_type` define driver state, packet handler returns, scaling, and protocol IDs.
- `struct psmouse_protocol` describes each protocol's detect/init callbacks and behavioral flags.
- `struct psmouse` stores private protocol data, input device, `ps2dev`, resync work, identity strings, packet buffer, state counters, settings, protocol callbacks, reconnect/cleanup hooks, and passthrough hooks.
- `struct psmouse_attribute` plus `PSMOUSE_DEFINE_*` macros standardize per-device sysfs attributes.
- SMBus declarations are present when `CONFIG_MOUSE_PS2_SMBUS` is enabled, with no-op stubs otherwise.

## Control Flow

The header does not execute code but defines the callback contract: byte handlers return `PSMOUSE_GOOD_DATA`, `PSMOUSE_BAD_DATA`, or `PSMOUSE_FULL_PACKET`; protocol init functions mutate `struct psmouse`; sysfs helper macros route show/store through psmouse-aware wrappers; and optional SMBus helpers either call real module code or compile away.

## Dependencies

The definitions assume Linux kernel types including `struct input_dev`, `struct ps2dev`, `struct serio`, `struct work_struct`, `struct device_attribute`, and ssize/device types. Consumers include libps2, serio, input, and module code.

## Integration Points

Every assigned PS/2 protocol file includes this header or relies on its contracts. `psmouse-base.c` implements the declared helpers and owns `struct psmouse` lifecycle. Protocol drivers use callback fields to override packet handling, rate/resolution/scale, reconnect, disconnect, cleanup, polling, and passthrough behavior. Sysfs attributes in Elantech, Sentelic, Logitech, and the core use the macros defined here.

## Risks

`struct psmouse` is a dense cross-file contract; field semantics are assumed throughout the protocol drivers. Packet buffer size, state transitions, and callback return values must stay synchronized with core byte handling. Attribute macros embed static symbol names and protect flags; misuse can create unsafe sysfs operations while devices are active. SMBus stubs must match real signatures to keep conditional builds reliable.

## Test/Build Signals

Compile coverage across many `CONFIG_MOUSE_PS2_*` combinations is the primary signal. Runtime validation is indirect through protocol switching, packet handling, sysfs attributes, reconnect/disconnect, and SMBus companion behavior.
