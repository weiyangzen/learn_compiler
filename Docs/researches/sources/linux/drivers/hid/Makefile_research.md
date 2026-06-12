# Research: sources/linux/drivers/hid/Makefile

## Purpose
This Makefile composes the HID subsystem objects from Kconfig selections. It builds the HID core, optional helpers, special vendor drivers, and subdirectories such as `bpf/`, `amd-sfh-hid/`, transport drivers, and sensor-hub support.

## Important APIs/Data Structures
- `hid-y := hid-core.o hid-input.o hid-quirks.o` defines the core `hid.o` aggregate.
- `hid-$(CONFIG_DEBUG_FS)` and `hid-$(CONFIG_HID_HAPTIC)` add optional core pieces.
- `obj-$(CONFIG_HID_BPF) += bpf/` includes HID-BPF.
- `obj-$(CONFIG_AMD_SFH_HID) += amd-sfh-hid/` includes AMD Sensor Fusion Hub.
- Many `obj-$(CONFIG_HID_*)` entries map Kconfig symbols to driver objects.
- Composite variables such as `hid-logitech-y`, `hid-wiimote-y`, and `wacom-objs` define multi-object modules.

## Control Flow
There is no runtime flow. At build time, Kbuild expands `obj-*` and aggregate object lists according to the selected configuration. Subdirectory entries hand off compilation to nested Makefiles.

## Dependencies
The Makefile depends on symbols defined in `drivers/hid/Kconfig` and the sourced child Kconfig files. It also depends on Kbuild naming rules that match aggregate object variables, such as `amd_sfh-objs` in the AMD SFH subdirectory.

## Integration Points
This is the build bridge between HID Kconfig choices and compiled kernel artifacts. In this work item, it is the only top-level build file that pulls in `drivers/hid/bpf/` and `drivers/hid/amd-sfh-hid/`.

## Risks
Object names must stay synchronized with source filenames and Kconfig symbols. Adding a Kconfig option without a matching Makefile entry silently omits code; adding an object without a reachable symbol can produce unexpected built-in code.

## Test/Build Signals
Build coverage should include `CONFIG_HID=y`, `CONFIG_HID_BPF=y`, and `CONFIG_AMD_SFH_HID=m/y`. `make drivers/hid/` or a full kernel build catches missing objects, bad aggregate names, and subdirectory integration errors.
