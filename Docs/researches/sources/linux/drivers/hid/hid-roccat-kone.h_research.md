# Research: sources/linux/drivers/hid/hid-roccat-kone.h

## Purpose
This header defines the original ROCCAT Kone protocol and driver state used by `hid-roccat-kone.c`.

## Important APIs/Data Structures
Major packed structs are `kone_keystroke`, `kone_button_info`, `kone_light_info`, `kone_profile`, `kone_settings`, `kone_mouse_event`, and `kone_roccat_report`. Enums describe button function types, button numbers, polling rates, mouse event codes, and USB command values. `struct kone_device` is the driver's full cached state and synchronization object.

## Control Flow
The header has no executable flow. The C file uses these layouts for whole-structure binary sysfs transfer, checksum calculation, interrupt-event interpretation, and ROCCAT userspace event emission.

## Dependencies
The file depends on Linux fixed-width type definitions and uses packed layout attributes plus `struct_group()` inside the interrupt event layout.

## Integration Points
The structures define the ABI between firmware, kernel sysfs files, and ROCCAT userspace tooling. `kone_command_*` values feed direct USB control transfers rather than the newer common2 wrapper.

## Risks
The profile struct is large and embeds arrays of button and light data, so any packing or endian mismatch can corrupt device configuration. The event layout includes a grouped wipe region that the C driver zeroes for duplicate suppression, so offsets must remain exact.

## Test/Build Signals
Build catches layout references and enum names. Runtime validation is needed for binary file sizes, checksum-compatible writes, and decoded interrupt events.
