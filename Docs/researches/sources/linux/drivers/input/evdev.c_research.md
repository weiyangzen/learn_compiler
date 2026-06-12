# Research: sources/linux/drivers/input/evdev.c

## Purpose

`evdev.c` implements the generic event character-device interface for Linux input devices. It creates `/dev/input/event*` nodes, delivers raw `struct input_event` packets to userspace, accepts event injection and configuration ioctls, and bridges input-core handlers to file operations.

## Important APIs/Data Structures

- `struct evdev` owns the `input_handle`, character device, per-device mutex, client list, optional grab owner, and liveness flag.
- `struct evdev_client` owns a per-open circular event buffer, packet markers, wait queue, async notification state, clock selection, revoke flag, and optional per-event masks.
- `evdev_fops` exposes `.read`, `.write`, `.poll`, `.open`, `.release`, `.unlocked_ioctl`, optional `.compat_ioctl`, and `.fasync`.
- `evdev_handler` is an `input_handler` using `.events = evdev_events`, so it receives batches of `struct input_value`.
- Key ioctls include `EVIOCG*`, `EVIOCS*`, `EVIOCGMASK`, `EVIOCSMASK`, `EVIOCGMTSLOTS`, `EVIOCGRAB`, `EVIOCREVOKE`, `EVIOCSFF`, and `EVIOCRMFF`.

## Control Flow

Module init registers `evdev_handler` with the input core. When a matching input device appears, `evdev_connect()` reserves a minor, allocates `struct evdev`, registers the input handle, initializes a `cdev`, and publishes the device node. Opening the node allocates an `evdev_client`, attaches it to the RCU client list, and opens the underlying input device on the first user.

Input events enter through `evdev_events()`. If a client has grabbed the device, only that client receives values; otherwise all clients do. `evdev_pass_values()` applies per-client masks, timestamps values using the selected input clock, coalesces packets around `SYN_REPORT`, queues `SYN_DROPPED` on overflow, wakes poll/read waiters, and sends `SIGIO`.

Userspace reads complete packets from the circular buffer. Writes parse user `input_event` records through `input_event_from_user()` and inject them into input core. Ioctls query device identity/capability/state, update key maps and absinfo, manage force-feedback effects, switch clocks, configure event masks, and revoke clients.

## Dependencies

This file depends on the input core (`input_register_handler`, `input_open_device`, `input_inject_event`, `input_get_timestamp`), input UAPI event and ioctl contracts, character-device infrastructure, RCU, wait queues, fasync, `uaccess`, and `input-compat.c` helpers for compat event/effect layout.

## Integration Points

`evdev` is the main userspace ABI for modern input consumers such as libinput, compositors, games, and test tools. It integrates with force feedback through `input_ff_upload()` and `input_ff_erase()`, multitouch through `EVIOCGMTSLOTS`, exclusive routing through input grabs, and device discovery through the input class minor namespace.

## Risks

Ring-buffer overflow and clock changes intentionally synthesize `SYN_DROPPED`; clients must resynchronize state. Lock ordering between `dev->event_lock`, `client->buffer_lock`, and `evdev->mutex` is delicate, especially around state ioctls that flush queued events. Revoked or disconnected devices return `-ENODEV` while existing blocked reads are woken. Compat bitmap handling has endian-specific paths that can break 32-bit userspace if changed casually.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_INPUT_EVDEV` and optional `CONFIG_COMPAT`. Runtime signals include creation of `/dev/input/event*`, readable `EVIOCGVERSION`/`EVIOCGID`/`EVIOCGBIT` responses, poll wakeups after `SYN_REPORT`, correct `SYN_DROPPED` behavior under overflow, functioning `EVIOCGRAB` exclusivity, and force-feedback upload/erase paths returning expected errors on devices without `EV_FF`.
