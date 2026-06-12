# Research: sources/linux/tools/testing/selftests/hid/tests/base.py

## Purpose

`tests/base.py` provides the shared pytest harness for hid-tools based UHID tests. It defines generic application-to-evdev matching rules, a UHID test device wrapper, kernel module and HID-BPF descriptors, the base test-case fixture flow, common input-event assertions, HID-BPF loader helpers, and temporary udev rules that keep synthetic devices out of unrelated userspace processing.

## Important APIs/Data Structures

- `application_matches` maps HID application names to `EvdevMatch` requirements for accelerometer, gamepad, joystick, keyboard, mouse, pad, pen, touchpad, and touchscreen nodes.
- `UHIDTestDevice` extends `BaseDevice`, installs the shared application matching map, and normalizes names to the `uhid test` prefix.
- `HidBpf` and `KernelModule` dataclasses describe BPF object files and kernel modules required by tests.
- `BaseTestCase.TestUhid` supplies reusable pytest fixtures and assertions: `context`, `check_taint`, `load_kernel_module`, `new_uhdev`, `test_creation`, `assertInputEventsIn()`, `assertInputEvents()`, and `debug_reports()`.
- `HIDTestUdevRule` manages temporary udev rules in `/run/udev/rules.d`.

## Control Flow

For each test, `context()` creates the device through `create_device()`, installs the udev rule context, creates the kernel UHID device, dispatches UHID events until the kernel is ready, optionally loads HID-BPF programs, yields to the test body, unloads HID-BPF programs, and clears `self.uhdev`. `check_taint()` snapshots `/proc/sys/kernel/tainted` before the test and asserts it is unchanged afterward.

Kernel module loading uses `modprobe` if the expected sysfs driver/module path does not exist. HID-BPF loading calls `udev-hid-bpf add` for each object under the kernel tree's `drivers/hid/bpf/progs`, dispatching UHID events while the helper runs and waiting for an extra bind when a report descriptor fixup is expected.

## Dependencies

The file depends on pytest, libevdev, hid-tools classes via `base_device.py`, system tools `modprobe`, `udevadm`, `systemd-hwdb`, and optionally `udev-hid-bpf`. It also assumes root permissions for UHID, udev rule creation, sysfs access, and module loading.

## Integration Points

Device-specific test modules subclass `BaseTestCase.TestUhid` directly or indirectly. `test_gamepad.py` uses `HidBpf` for Raptor descriptor fixup, while `test_apple_keyboard.py` uses `KernelModule` to load `hid-apple`. `conftest.py` creates a session-level `HIDTestUdevRule` context so the rule lifetime spans the pytest session.

## Risks

The fixture flow is environment-sensitive: missing permissions, missing kernel tree, missing helper binaries, slow udev binds, or unrelated kernel taint changes can skip or fail tests. The udev rule manager uses reference counting and assumes a specific session-plus-test nesting pattern. HID-BPF loading removes existing programs for the test device, which is appropriate for isolated synthetic devices but risky if naming or sysfs targeting changes.

## Test/Build Signals

Signals include successful pytest collection, `test_creation()` passing for each subclass, no kernel taint changes, expected evdev node discovery, successful module load or skip, successful `udev-hid-bpf` add/remove where requested, and clean temporary udev rule removal at session end.
