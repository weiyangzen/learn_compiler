# Research: sources/linux/tools/testing/selftests/hid/tests/test_usb_crash.py

## Purpose

`test_usb_crash.py` verifies that creating UHID-emulated devices with `BUS_USB` identities does not crash kernel HID drivers that expect real USB backing structures. The test intentionally focuses on kernel robustness rather than detailed input behavior.

## Important APIs and Data Structures

- `USBDev` subclasses `base.UHIDTestDevice` and supplies a compact mouse report descriptor with buttons and relative X/Y axes.
- `USBDev.__init__()` passes the descriptor, `"Mouse"` application, and caller-provided bus/vendor/product input info to the base UHID device constructor.
- `USBDev.is_ready()` always returns `True` to avoid waiting for udev readiness that may not exist for intentionally unusual descriptors.
- `USBDev.get_evdev()` returns `"OK"` as a stub because the test does not need an evdev node.
- `TestUSBDevice.new_uhdev` is a pytest fixture that consumes the generated `usbVidPid` parameter, loads the selected kernel module, and creates a `USBDev` with `BUS_USB` input info.

## Control Flow

The generated `usbVidPid` fixture supplies a kernel module name plus VID/PID. `new_uhdev` records those values, loads the kernel module through the base test helper, and creates a UHID mouse-like device using the USB bus type. The sole test method, `test_creation()`, asserts `True`; the meaningful outcome is whether fixture setup and the surrounding base fixtures complete without a kernel crash or taint failure.

## Dependencies

The test depends on `.base`, pytest fixture generation from the HID selftest `conftest.py`, kernel module loading support in the base harness, UHID, and logging. It also relies on a base fixture such as `check_taint` to detect kernel damage around the empty test body.

## Integration Points

The file integrates with the broader HID pytest suite by accepting generated module/VID/PID combinations and by using `base.BaseTestCase.TestUhid`. It exercises HID driver probe paths that are selected by USB-like input metadata even though the device is provided by UHID rather than a physical USB device.

## Risks

Because `get_evdev()` and `is_ready()` bypass normal readiness checks, this test is narrowly scoped to creation/probe robustness and will not catch input-event regressions. The intentionally empty assertion can look redundant unless read together with the fixture behavior. Failures may manifest as machine freezes, kernel oopses, taint, or early fixture errors instead of ordinary pytest assertion failures.

## Test/Build Signals

The main pass signal is successful pytest completion for every generated module/VID/PID parameter without kernel crash, taint, oops, or hang. Missing module support or broken fixture generation would surface before the trivial assertion runs. In VM-based runs, dmesg/oops checks from the HID selftest harness provide the important failure signal.
