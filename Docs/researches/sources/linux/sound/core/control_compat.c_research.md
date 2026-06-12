# Research: sources/linux/sound/core/control_compat.c

## Purpose
This file is the 32-bit compatibility layer for the ALSA control character-device API. It is included by the native control implementation and translates compat ioctl payloads into native `snd_ctl_*` calls without duplicating the control core.

## Important APIs/Data Structures
Key compat structures are `snd_ctl_elem_list32`, `snd_ctl_elem_info32`, `snd_ctl_elem_value32`, and the x86 x32-specific `snd_ctl_elem_value_x32`. The exported surface is internal to `control.c`: `snd_ctl_ioctl_compat()` dispatches compat ioctl commands, while helpers translate element list, info, read, write, add, and replace operations. `copy_ctl_value_from_user()` and `copy_ctl_value_to_user()` are the central value-marshalling helpers.

## Control Flow
`snd_ctl_ioctl_compat()` first forwards layout-compatible commands to `snd_ctl_ioctl()`. For element-list/info/value ioctls it copies the 32-bit structure, resolves control type/count with `get_ctl_type()`, invokes the native control operation, and copies results back to the compat layout. Add/replace copies element metadata and rewrites enumerated name pointers through `compat_ptr()`. Unknown commands are offered to registered compat control ioctl handlers under `snd_ioctl_rwsem`.

## Dependencies
The file depends on Linux compat/uaccess helpers, ALSA control core functions, card power synchronization via `snd_power_ref_and_wait()`, and control list locking through `card->controls_rwsem`.

## Integration Points
It plugs into the native control file operations as `.compat_ioctl`. It also extends the global control ioctl extension list, allowing hwdep or other ALSA layers to register compat handlers.

## Risks
The risky areas are ABI layout assumptions, pointer truncation/expansion, and type-dependent value sizing. `get_elem_size()` must remain aligned with native control element storage, especially for IEC958, bytes, integer64, and enumerated controls. Missing power unrefs or read-side lock mistakes would affect hotplug and suspend paths.

## Test/Build Signals
Build coverage requires `CONFIG_COMPAT`; x32-specific paths require `CONFIG_X86_X32_ABI`. Runtime signals include successful 32-bit `amixer`/alsa-lib control enumeration, read/write, TLV passthrough, and user-control add/replace on a 64-bit kernel.
