# Research: sources/linux/drivers/input/input-compat.c

## Purpose

`input-compat.c` centralizes 32-bit compatibility conversions for input events, force-feedback effects, and bitmap string formatting. It lets evdev, procfs, and sysfs code handle native and compat userspace layouts through common helpers.

## Important APIs/Data Structures

- `input_event_from_user()` copies either native `struct input_event` or compat `struct input_event_compat` into the native form.
- `input_event_to_user()` performs the reverse conversion for reads.
- `input_ff_effect_from_user()` validates and copies native or compat `struct ff_effect`; compat mode fixes the custom periodic-data pointer.
- `input_bits_to_string()` formats capability bit words differently for compat callers.
- Exported symbols are GPL-only for the event and force-feedback copy helpers.

## Control Flow

When `CONFIG_COMPAT` is enabled, helpers check `in_compat_syscall()`. Event conversion also honors `COMPAT_USE_64BIT_TIME`; compat callers without 64-bit time use the smaller `input_event_compat` timestamp fields. Force-feedback conversion requires the ioctl payload size to match the expected native or compat struct. For compat custom periodic effects, the trailing pointer field is converted with `compat_ptr()`.

When `CONFIG_COMPAT` is disabled, the same APIs reduce to strict native-size checks and direct `copy_from_user()` or `copy_to_user()` operations. Bitmap formatting prints full native words in non-compat builds.

## Dependencies

The file depends on `input-compat.h`, `linux/uaccess.h`, `linux/compat.h`, input UAPI structs, and kernel string formatting. It is used by evdev and input core display paths.

## Integration Points

Evdev read/write paths call the event helpers so 32-bit processes see their ABI-sized events. Evdev force-feedback upload calls `input_ff_effect_from_user()`. Input procfs/sysfs bitmap printing uses `input_bits_to_string()` to keep output compatible with callers that expect 32-bit words.

## Risks

Incorrect size checks can either reject valid compat userspace or copy the wrong layout. The compat force-feedback conversion relies on `custom_data` being the last pointer needing adjustment; future UAPI layout changes must revisit this assumption. Time-field compatibility is tied to `COMPAT_USE_64BIT_TIME`, so timestamp ABI mistakes are user visible.

## Test/Build Signals

Build signals include compiling both `CONFIG_COMPAT=y` and `CONFIG_COMPAT=n` variants. Runtime signals include 32-bit evdev clients reading/writing events with the expected record size, `EVIOCSFF` accepting compat force-feedback effects, and procfs bitmap output matching legacy word-width expectations.
