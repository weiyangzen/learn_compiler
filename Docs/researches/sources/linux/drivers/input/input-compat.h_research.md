# Research: sources/linux/drivers/input/input-compat.h

## Purpose

`input-compat.h` declares compatibility structures and helper APIs used by the input subsystem to bridge native kernel input types with 32-bit userspace ABIs.

## Important APIs/Data Structures

- `struct input_event_compat` is the 32-bit-compatible event layout with compat timestamp fields.
- `struct ff_periodic_effect_compat` mirrors periodic force-feedback effects with a `compat_uptr_t custom_data` pointer.
- `struct ff_effect_compat` mirrors `struct ff_effect` for compat ioctls.
- `input_event_size()` returns the userspace event record size for the current syscall ABI.
- Declarations cover event copy helpers, force-feedback effect copy, and bitmap formatting.

## Control Flow

Under `CONFIG_COMPAT`, the header defines compat layouts and makes `input_event_size()` choose `struct input_event_compat` for compat syscalls that do not use 64-bit time. Otherwise it returns `sizeof(struct input_event)`. In non-compat builds, only the native `input_event_size()` inline is provided, while the function declarations still expose the same helper API.

## Dependencies

The header depends on `linux/compiler.h`, `linux/compat.h`, and `linux/input.h`. Its declarations are implemented in `input-compat.c` and consumed by evdev and input core files.

## Integration Points

Evdev uses `input_event_size()` to validate read/write byte counts and iterate user buffers. The helper declarations allow event and force-feedback conversion without duplicating compat layout knowledge in each input handler.

## Risks

The compat structs must remain ABI-compatible with the UAPI expected by 32-bit userspace. Any mismatch in field order, size, or pointer handling would corrupt event or force-feedback transfers. `input_event_size()` is used for buffer stepping, so a wrong size causes partial reads/writes or misaligned event parsing.

## Test/Build Signals

Build signals include successful inclusion from both compat and non-compat configurations. Runtime signals include correct evdev record sizes for native and 32-bit processes, and force-feedback upload structures being accepted only at the appropriate ABI size.
