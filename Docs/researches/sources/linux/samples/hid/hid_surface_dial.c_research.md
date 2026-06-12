# Research: sources/linux/samples/hid/hid_surface_dial.c

## Purpose

Userspace loader/configurator for the Surface Dial HID-BPF sample.

## Important APIs and Data Structures

Uses generated `hid_surface_dial.skel.h`, libbpf struct_ops attach, `bpf_prog_test_run_opts()` to execute the BPF syscall program, getopt `-r`, and sysfs HID id parsing.

## Control Flow

The program parses optional resolution, opens the skeleton, derives the HID id from the sysfs path, sets the struct_ops HID id, loads the BPF object, writes `resolution` and `physical` globals, attaches struct_ops, test-runs `set_haptic`, and sleeps until signaled.

## Dependencies

Depends on libbpf, BPF skeleton generation, HID-BPF kernel support, BPF syscall test-run support, and a Surface Dial sysfs device path.

## Integration Points

Built by the HID sample Makefile and paired with `hid_surface_dial.bpf.c` to attach report fixups and haptic configuration to the chosen device.

## Risks

Resolution parsing accepts any nonnegative integer but `physical = resolution / 72` may be zero; sysfs name parsing is format-specific; incorrect use on non-Surface-Dial devices can break reports until detached.

## Test and Build Signals

Build signal is linked `hid_surface_dial`. Runtime signal is successful attach, `set_haptic` returning through test-run args, changed dial reporting, and clean detach on signal.
