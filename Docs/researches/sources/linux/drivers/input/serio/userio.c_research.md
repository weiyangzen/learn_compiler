# Research: sources/linux/drivers/input/serio/userio.c

## Purpose
This file implements `/dev/userio`, a misc character device that lets userspace emulate a serio device. Userspace configures the virtual port type, registers it with the serio core, injects interrupt bytes, and reads bytes written back by serio protocol drivers.

## Important APIs/Data Structures
`struct userio_device` owns one virtual `struct serio`, a mutex for command serialization, a circular output buffer protected by `buf_lock`, a wait queue, and a `running` flag. Userspace entry points are `userio_char_open`, `userio_char_release`, `userio_char_read`, `userio_char_write`, and `userio_char_poll`. Commands are interpreted by `userio_execute_cmd()`.

## Control Flow
Open allocates per-file virtual serio state and wires `serio->write` to `userio_device_write()`. Userspace writes fixed-size `struct userio_cmd` commands. `USERIO_CMD_SET_PORT_TYPE` sets the serio type before registration, `USERIO_CMD_REGISTER` registers the port, and `USERIO_CMD_SEND_INTERRUPT` injects a byte through `serio_interrupt()`. Reads return bytes that protocol drivers write to the emulated device.

## Dependencies
The file uses the serio core, miscdevice registration, uapi `<linux/userio.h>`, circular buffer helpers, wait queues, spinlocks, mutexes, poll, and user copy helpers.

## Integration Points
It registers misc minor `USERIO_MINOR` and aliases `devname:userio`. Any serio protocol driver matching the configured type can bind to the virtual port once userspace issues the register command.

## Risks
The buffer is only 16 bytes, and overflow only warns while advancing the head. Port type cannot be changed after registration. Release must distinguish between registered and unregistered state because `serio_unregister_port()` frees the serio object.

## Test/Build Signals
Build signal is `module_driver(userio_misc, misc_register, misc_deregister)`. Runtime checks include opening `/dev/userio`, setting a nonzero type before register, observing a serio port appear, injecting bytes, and reading protocol-driver writes from the char device.
