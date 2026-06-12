# Research: sources/linux/tools/testing/selftests/hid/tests/test_tablet.py

## Purpose

`test_tablet.py` is a pytest/hid-tools selftest suite for stylus tablet HID devices. It emulates many real or quirked pen digitizers through UHID, drives synthetic pen state transitions, and verifies that the kernel HID/input stack reports sane evdev events for position, tool proximity, touch, eraser mode, barrel buttons, distance, and selected HID-BPF corrected devices.

## Important APIs and Data Structures

- `BtnTouch`, `ToolType`, and `BtnPressed` model evdev-visible touch, tool, and stylus button states.
- `PenState` is the central state machine. It maps evdev state back to logical pen states with `from_evdev()`, applies event batches with `apply()`, and exposes legal, tolerated, and intentionally broken transition sequences.
- `Pen` stores report fields such as `x`, `y`, `tipswitch`, `tippressure`, `inrange`, `invert`, `eraser`, tilt, twist, distance, and barrel switches. It also checks final evdev state with `assert_expected_input_events()`.
- `PenDigitizer` derives from `base.UHIDTestDevice`, parses report fields for a selected application/physical collection, builds HID reports with `create_report()`, and injects them with `call_input_event()`.
- Device subclasses such as `GXTP_pen`, `USIPen`, `XPPen_ArtistPro16Gen2_28bd_095b`, `XPPen_Artist24_28bd_093a`, `Huion_Kamvas_Pro_19_256c_006b`, and `Wacom_2d1f_014b` encode device-specific report quirks.
- Test classes instantiate concrete HID descriptors and, for several devices, attach `HidBpf` programs such as `XPPen__ArtistPro16Gen2.bpf.o`, `XPPen__Artist24.bpf.o`, and `Huion__Kamvas-Pro-19.bpf.o`.

## Control Flow

Pytest creates each concrete `BaseTest.TestTablet` subclass device through `create_device()`. The test harness starts from `PEN_IS_OUT_OF_RANGE`, uses `move_to()` to mutate a `Pen` object into the next requested logical state, sends the corresponding HID input report through UHID, reads evdev events with `next_sync_events()`, and validates both the final evdev values and each intermediate `SYN_REPORT`-delimited transition. Parametrized tests iterate over legal Windows pen state transitions, historically tolerated direct contact/erase paths, button sequences, invert/eraser sequences, broken-but-supported transitions, and Z-as-distance behavior when the descriptor exposes the required usages.

Device-specific subclasses can alter this flow by rewriting report data, injecting intermediate out-of-range states, compensating for physical tilt offsets, or mapping nonstandard fields into expected logical button/eraser semantics before the base UHID event injection runs.

## Dependencies

The file depends on local HID selftest infrastructure from `.base`, `base.UHIDTestDevice`, `base.BaseTestCase.TestUhid`, and `HidBpf`; external Python modules `pytest`, `libevdev`, and `hidtools.util.BusType`; and kernel evdev behavior exposed through UHID. It also depends on BPF object files for selected tablet repairs and on descriptors embedded directly in this file.

## Integration Points

The tests integrate with the kernel HID parser, UHID emulation, hid-input event generation, evdev state tracking, and HID-BPF fixup path. The device test classes are discovered by pytest under the HID selftest suite. Their descriptors and `input_info` tuples select USB or I2C bus/vendor/product identities to trigger kernel driver paths and quirks.

## Risks

The report descriptors are large and device-specific, so small descriptor edits can change parsed fields and silently skip or alter test coverage. The state-machine checks distinguish strict legal transitions from tolerated historical behavior; loosening the wrong path can mask regressions, while tightening tolerated paths can break existing hardware behavior. Some device emulations deliberately reproduce broken firmware patterns, so the apparent odd transitions are test inputs rather than cleanup targets. HID-BPF-dependent tests require matching built BPF objects.

## Test/Build Signals

Useful signals are pytest pass/fail results for the parametrized tablet classes, absence of unexpected kernel warnings/oopses when run under the HID VM harness, and evdev event diffs printed by `debug_reports()` when assertions fail. Skip signals occur when a descriptor lacks optional usages such as `Barrel Switch`, `Secondary Barrel Switch`, `Third Barrel Switch`, `Invert`, or `Z`. Build/test readiness also depends on having the HID selftest Python environment, UHID access, and any referenced HID-BPF objects available.
