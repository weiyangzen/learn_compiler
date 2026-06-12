# Research: sources/linux/tools/testing/selftests/hid/tests/test_sony.py

## Purpose

This file is a pytest suite for Sony PlayStation HID controller behavior in the Linux HID selftests. It uses hid-tools Sony controller emulators for PS3, PS4 DualShock 4, and PS5 DualSense devices, binds them to the relevant kernel driver modules, sends synthetic controller reports, and validates evdev, power-supply, sensor, LED, and touchpad behavior.

The suite is structured so PS4 and PS5 controllers share the same behavioral tests for accelerometer, gyroscope, battery, and touchpad multitouch. Separate calibrated subclasses provide deterministic sensor calibration data that matches the emulated feature reports, making expected evdev sensor values stable across hid-tools changes.

## Important APIs and Data Structures

- `PS3_MODULE = KernelModule("sony", "hid_sony")` declares the older Sony HID driver module used by the PS3 controller tests.
- `PS4_MODULE` and `PS5_MODULE` both use `KernelModule("playstation", "hid_playstation")`, matching the newer PlayStation driver used for DualShock 4 and DualSense devices.
- `SonyBaseTest.SonyTest` inherits `BaseTest.TestGamepad`, reusing common gamepad creation, button, axis, and debug helpers from `test_gamepad`.
- `SonyBaseTest.SonyPS4ControllerTest` extends `SonyTest` and contains the shared PS4/PS5 tests: `test_accelerometer`, `test_gyroscope`, `test_battery`, `test_mt_single_touch`, and `test_mt_dual_touch`.
- `PS3Controller`, `PS4ControllerBluetooth`, `PS4ControllerUSB`, `PS5ControllerBluetooth`, `PS5ControllerUSB`, and `PSTouchPoint` come from `hidtools.device.sony_gamepad` and provide the emulated device models plus touchpad point objects.
- `application_matches` from `.base` is assigned onto controller instances so the shared harness can match evdev nodes by application name.
- `CalibratedPS4Controller` and `CalibratedPS5Controller` define `accelerometer_calibration_data` and `gyroscope_calibration_data` dictionaries. These are mixed into USB and Bluetooth controller classes so generated reports and expected kernel-calibrated values line up.
- `libevdev.InputEvent` and evdev value/slot access are the assertion surface for input events.
- `BusType.BLUETOOTH` is used to gate battery discharging assertions that only apply to wireless transport.

## Control Flow

Pytest discovers concrete controller classes and calls their `create_device()` methods through the inherited base harness. Each `create_device()` instantiates a hid-tools controller model, assigns `application_matches`, and returns it for UHID setup.

`TestPS3Controller` binds to `hid_sony`. Its autouse `start_controller()` fixture presses button 17, representing the PlayStation button, to put the emulated PS3 controller into a state where the kernel accepts events. It then drains pending udev events with repeated `dispatch(10)` calls. The nested `test_led` definition appears indented inside the fixture body, so as written it is a local function rather than a pytest-discovered method.

`TestPS4ControllerBluetooth` and `TestPS4ControllerUSB` bind to `hid_playstation` through `SonyPS4ControllerTest` and instantiate calibrated DualShock 4 Bluetooth or USB models. `TestPS5ControllerBluetooth` and `TestPS5ControllerUSB` explicitly set `kernel_modules = [PS5_MODULE]` and instantiate calibrated DualSense Bluetooth or USB models.

The accelerometer test iterates x, y, and z over `range(-32000, 32000, 4000)`. For each value it sends a report with one updated accelerometer component, reads events from the `"Accelerometer"` evdev node, asserts the relevant ABS axis event is present, and verifies the current evdev value is within +/-1 of the requested value.

The gyroscope test similarly iterates roll axes over `range(-2000000, 2000000, 200000)`, sends one component at a time, and checks `ABS_RX`, `ABS_RY`, and `ABS_RZ` on the `"Accelerometer"` node. Because internal sensor data is 16-bit while calibrated values are wider, it accepts +/-64.

The battery test verifies that the emulated controller exposes a power-supply class, then drives capacity values from 5 to 95 in increments of 10 and expects the kernel-facing capacity to match. It tests Bluetooth-only discharging behavior when the cable is disconnected, then tests charging status at low and full capacity and finally status `"Full"` when the emulated battery's `full` flag is set.

The touchpad single-touch test gets the `"Touch Pad"` evdev node, sends a `PSTouchPoint(1, 50, 100)`, and expects `BTN_TOUCH`, slot 0 tracking ID 0, and matching X/Y coordinates. It then clears `tipswitch`, sends another report, and expects touch release and tracking ID -1.

The touchpad dual-touch test sends one touch, then two touches, then releases them in sequence. It verifies stable `BTN_TOUCH` state, avoids false position events for stale values, checks slot 0 and slot 1 tracking IDs and positions, and confirms both slots are released at the end.

## Dependencies

- `.base.application_matches` and `.base.KernelModule` provide evdev matching and module declarations.
- `.test_gamepad.BaseTest` provides the common UHID gamepad pytest harness, event helpers, and button assertion methods.
- `hidtools.device.sony_gamepad` supplies all controller emulators and `PSTouchPoint`.
- `hidtools.util.BusType` distinguishes Bluetooth from USB for battery status expectations.
- `libevdev` supplies event codes, event objects, evdev state access, and multitouch slot inspection.
- `pytest` provides fixtures and test discovery.
- The runtime environment needs UHID, evdev, power-supply class visibility for emulated devices, and the relevant kernel drivers: `hid_sony` and `hid_playstation`.

## Integration Points

The file integrates hid-tools Sony controller emulation with Linux kernel HID drivers. Reports generated by `PS3Controller`, DualShock 4, and DualSense model classes flow through UHID into `hid_sony` or `hid_playstation`; the tests observe the resulting evdev applications and power-supply state.

Sensor integration is especially tied to feature-report calibration. The calibrated mixins intentionally duplicate processed calibration coefficients from the kernel driver's calibration routines so tests remain deterministic when translating raw emulated sensor data to evdev ABS axes.

Touchpad integration uses the same evdev multitouch slot contract as other HID multitouch tests but through Sony controller reports rather than generic touchscreen descriptors. Battery integration crosses from HID reports into the kernel power-supply interface exposed by the emulated controller.

## Risks

- Calibration expectations are coupled to the emulated feature reports and to kernel calibration math. If either changes, the +/-1 accelerometer and +/-64 gyroscope tolerances may need review.
- The PS3 LED test appears nested under the `start_controller()` fixture rather than declared as a class method, so pytest likely does not collect it as an independent test. If LED coverage is intended, this indentation is suspicious.
- Battery status expectations differ by transport. Incorrect `bus` reporting on an emulated device can make Bluetooth-only assertions run or skip incorrectly.
- The shared PS4 controller test class is reused for PS5 controllers. This is efficient, but any behavior that diverges between DualShock 4 and DualSense needs explicit override tests.
- Touchpad assertions assume two-slot ordering and tracking ID allocation are stable in the kernel driver.
- The autouse PS3 startup fixture drains udev events synchronously; unexpected event timing could affect follow-on assertions inherited from the gamepad base tests.

## Test/Build Signals

The principal signal is running this file through the HID selftest pytest harness in an environment with UHID, evdev access, python-libevdev, pytest, hid-tools, and available `hid_sony` and `hid_playstation` drivers. Passing tests indicate that Sony controller emulation binds correctly, gamepad base behavior remains intact, calibrated sensor axes round-trip within tolerance, power-supply capacity/status mapping works, and PS4/PS5 touchpad reports produce the expected multitouch evdev state.

Important failure signals include missing `"Accelerometer"` or `"Touch Pad"` evdev nodes, absent ABS axis events, values outside calibration tolerances, missing power-supply state, wrong Bluetooth charging/discharging status, incorrect `BTN_TOUCH` transitions, or slot tracking IDs that do not match the expected press/release sequence.
