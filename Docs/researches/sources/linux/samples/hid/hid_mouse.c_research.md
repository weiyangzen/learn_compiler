# Research: sources/linux/samples/hid/hid_mouse.c

## Purpose

Userspace libbpf loader for the HID mouse BPF sample.

## Important APIs and Data Structures

Uses generated `hid_mouse.skel.h` APIs, `bpf_map__attach_struct_ops()`, sysfs HID device path parsing, signals, and libbpf skeleton lifecycle functions.

## Control Flow

Main validates a sysfs HID device path, opens the skeleton, derives the HID id from the device directory name after checking `uevent`, stores it in the struct_ops object, loads the BPF program, attaches the struct_ops map, then sleeps until a signal destroys the skeleton.

## Dependencies

Depends on libbpf, generated skeletons from BPF object files, valid `/sys/bus/hid/devices/...` paths, and kernel HID-BPF support.

## Integration Points

Built by `samples/hid/Makefile`; it attaches `hid_mouse.bpf.c` behavior to one HID device selected by the user.

## Risks

The HID id parser assumes the kernel HID sysfs naming shape; the BPF program is device-specific and can make other devices unusable until detached; some error paths return without destroying the opened skeleton.

## Test and Build Signals

Build signal is linked `hid_mouse` with generated skeleton. Runtime signals are successful load/attach, behavior change on the target HID device, and detachment after Ctrl-C/SIGTERM.
