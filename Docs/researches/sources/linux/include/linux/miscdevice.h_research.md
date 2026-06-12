# Research: sources/linux/include/linux/miscdevice.h

## Purpose
This header defines the misc character-device registration interface and fixed minor-number assignments for devices under misc major 10.

## Important APIs/Data Structures
It lists many fixed minor constants such as watchdog, rtc, nvram, tun, fuse, kvm, rfkill, and others. `MISC_DYNAMIC_MINOR` requests dynamic minor allocation. `struct miscdevice` holds minor, name, file operations, list linkage, parent/created device, attribute groups, node name, and mode. Public APIs are `misc_register()` and `misc_deregister()`, plus helper macros `builtin_misc_device()`, `module_misc_device()`, and `MODULE_ALIAS_MISCDEV()`.

## Control Flow
A driver initializes `struct miscdevice`, registers it to create the character device node, serves file operations through `fops`, then deregisters on teardown unless using the module/builtin helper macros.

## Dependencies
It includes major numbers, list, types, and device headers, and references `struct file_operations` from normal character-device include context.

## Integration Points
The file integrates simple character drivers with the misc core, device model, module aliasing, and user-visible `/dev` nodes.

## Risks
Fixed minor values are globally shared and must not collide. Dynamic minors should be used unless a stable ABI requires a fixed number. The `miscdevice` storage must remain valid while registered.

## Test/Build Signals
Build signals include drivers compiling with initialized `struct miscdevice`. Runtime signals include successful node creation, correct major/minor, module autoload aliases, working file operations, and clean deregistration without dangling device nodes.
