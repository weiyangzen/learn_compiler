# Research: sources/linux/sound/core/timer_compat.c

## Purpose

`timer_compat.c` provides 32-bit userspace ioctl compatibility for the ALSA timer character device when the kernel is built with `CONFIG_COMPAT`. It is included directly by `timer.c` and adapts ABI structures whose layout differs between 32-bit user processes and the native kernel ABI.

## Important APIs/Data Structures

- `struct snd_timer_gparams32` is the packed 32-bit form of global timer parameters, with explicit 32-bit period numerator and denominator.
- `struct snd_timer_info32` mirrors timer info with 32-bit scalar fields and fixed strings.
- `snd_timer_user_gparams_compat()` copies the 32-bit global-parameter fields and delegates to `timer_set_gparams()`.
- `snd_timer_user_info_compat()` fills 32-bit timer info for the selected timer instance.
- `__snd_timer_user_ioctl_compat()` maps compatible ioctl numbers to either the native timer ioctl dispatcher or compatibility-specific helpers.
- `snd_timer_user_ioctl_compat()` wraps compatibility dispatch under `tu->ioctl_lock`.

## Control Flow

Compat ioctl handling starts from `snd_timer_f_ops.compat_ioctl` in `timer.c`. The wrapper converts the integer argument through `compat_ptr()`, locks the per-file ioctl mutex, and switches on the command. Commands whose payload layout is native-safe are forwarded to `__snd_timer_user_ioctl()` with `compat=true`. Layout-sensitive commands are handled locally: 32-bit global parameters are copied field by field, 32-bit timer info is generated from the current selected timer, and status ioctls call the 32-bit or 64-bit status helpers from `timer.c`.

## Dependencies

- Included only from `timer.c`, so it relies on static functions and types defined there, including `timer_set_gparams()`, `snd_timer_user_status32()`, `snd_timer_user_status64()`, `__snd_timer_user_ioctl()`, and `struct snd_timer_user`.
- Uses `<linux/compat.h>`, `compat_ptr()`, `copy_from_user()`, `copy_to_user()`, and `get_user()`.
- Depends on ALSA timer UAPI ioctl numbers and data structures from the enclosing compilation unit.

## Integration Points

- Integrates with `/dev/snd/timer` file operations via `.compat_ioctl`.
- Preserves the native timer behavior for compatible commands while correcting layout differences for `GPARAMS`, `INFO`, and status commands.
- Shares the same selected timer instance and locking as native ioctls.

## Risks

- Because this file is included rather than compiled separately, static symbol names and definitions in `timer.c` are part of its contract.
- Ioctl direction macros for compat status commands must match the historical ABI command numbers even when the native command definitions differ.
- Field-by-field copies need to stay synchronized with UAPI structure changes.
- Returning `-ENOIOCTLCMD` for unknown compat commands must remain compatible with VFS ioctl fallback behavior.

## Test/Build Signals

- Build with `CONFIG_COMPAT=y` should compile `timer.c` with this include path enabled.
- 32-bit userspace tests on a 64-bit kernel should cover `PVERSION`, `TREAD`, `GINFO`, `GPARAMS32`, `INFO32`, `STATUS32`, `STATUS64`, `SELECT`, and start/stop controls.
- Negative tests should verify `-EBADFD` for info without a selected timer and `-EFAULT` for invalid user pointers.
