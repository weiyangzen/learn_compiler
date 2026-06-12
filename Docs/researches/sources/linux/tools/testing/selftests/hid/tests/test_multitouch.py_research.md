# Research: sources/linux/tools/testing/selftests/hid/tests/test_multitouch.py

## Purpose

This file is a pytest suite for the Linux HID multitouch selftests. It creates synthetic UHID devices with real or reduced HID report descriptors, loads the `hid-multitouch` kernel module through the shared test harness, sends multitouch reports into the kernel, and verifies the resulting evdev state. Its coverage spans Windows 7 style touchscreens, Windows 8 precision touch devices, precision touchpads, vendor-specific descriptors, feature-report negotiation, kernel quirk handling, touch lifecycle behavior, palm/confidence handling, hover/in-range behavior, duplicate contact handling, and button reporting for touchpads.

The file deliberately contains many concrete device classes whose `create_device()` methods embed captured HID descriptors and USB/I2C identity tuples. Those classes mostly reuse the common test methods, so the suite acts as a descriptor regression matrix for many known hardware models rather than as a small set of hand-written synthetic tests.

## Important APIs and Data Structures

- `KERNEL_MODULE = base.KernelModule("hid-multitouch", "hid_multitouch")` declares the kernel module needed by the shared UHID pytest harness.
- `mt_quirks` maps named kernel multitouch quirks to bit positions. The tests use the names as metadata on synthetic devices and assert that any declared quirk is in this known set.
- `Data` is an empty dynamic carrier used for global report fields such as contact count, scan time, and button states.
- `Touch` models a finger contact. It exposes fields expected by hid-tools report generation: `contactid`, `x`, `y`, `cx`, `cy`, `tipswitch`, `confidence`, `tippressure`, `azimuth`, `inrange`, `width`, and `height`.
- `Pen` extends `Touch` for stylus-like fields: barrel button, invert, eraser, tilt, and twist. In this file it is defined as a reusable data model but the substantive tests focus on touch contacts.
- `Digitizer` extends `base.UHIDTestDevice`. It owns descriptor parsing, max-contact discovery, active application selection, report creation, and feature-report emulation.
- `Digitizer.msCertificationBlob(reportID)` returns a Microsoft certification feature collection appended to several Win8 descriptors.
- `Digitizer.event(slots, global_data=None, contact_count=None, incr_scantime=True)` is the core injection API. It increments scan time, limits emitted contacts to `max_contacts`, populates contact count and scan time, creates HID reports via hid-tools, sends them through `call_input_event()`, and returns the raw reports for debugging.
- `Digitizer.get_report()` replies to UHID feature report requests for descriptors with `Contact Max`.
- `Digitizer.set_report()` handles feature report writes with `Inputmode`, switching `cur_application` between `"Mouse"`, `"Touch Screen"`, and `"Touch Pad"` and preserving a special double-Inputmode bug behavior.
- `HIDButtonType` enumerates precision touchpad button layouts: clickpad, pressurepad, and discrete buttons.
- `PTP` extends `Digitizer` for precision touchpads. Its `event()` API tracks click, left, and right button state and emits those states as global report fields `b1`, `b2`, and `b3`.
- `MinWin8TSParallel`, `MinWin8TSHybrid`, and `Win8TSConfidence` build compact synthetic Windows 8 touch descriptors with parallel slots, hybrid reports, and confidence bits.
- `SmartTechDigitizer` wraps a large multi-application descriptor and overrides `create_report()` to force report ID 3. It also overrides `match_evdev_rule()` so the harness selects the correct touchscreen evdev node by checking `ABS_MT_POSITION_X` resolution.
- `BaseTest.TestMultitouch`, `BaseTest.TestWin8Multitouch`, and `BaseTest.TestPTP` define the inherited test contracts applied across the descriptor matrix.

## Control Flow

Pytest discovers concrete `Test*` classes. Each concrete class implements `create_device()` and returns a `Digitizer`, `PTP`, or specialized subclass with an embedded descriptor, optional `input_info`, optional `max_contacts`, and optional quirk names. The inherited `base.BaseTestCase.TestUhid` setup creates the UHID device, binds it to the kernel driver, discovers evdev nodes, and exposes `self.uhdev`.

The basic creation path runs `test_creation()`, which delegates to the base creation test, fetches the default evdev node, validates declared quirk names, asserts that evdev slot count matches `uhdev.max_contacts`, and verifies initial tracking IDs are released.

The descriptor sanity path runs `test_required_usages()` for all multitouch devices and `test_required_usages8()` for Win8 devices. These inspect parsed HID feature fields through `hidtools.hut.HUT` and assert that `Contact Max` and `Inputmode` appear under acceptable application collections.

Touch behavior tests construct `Touch` objects, call `uhdev.event(...)`, read synchronized evdev events with `uhdev.next_sync_events()`, and compare both event contents and current evdev state. `get_slot()` maps expected slot indexes through contact-ID quirks when devices bind slots by contact ID or contact ID minus one.

The base multitouch tests cover single touch press/release, two-finger transitions, triple contact handling, maximum contact count handling, and `CONTACT_CNT_ACCURATE` behavior. Release steps often clear `tipswitch` and, unless a device uses `VALID_IS_INRANGE`, also clear `inrange` so the report matches the target descriptor semantics.

The Win8 tests add checks for translated center versus touch coordinates, hover distance from `In Range`, duplicate contact ID handling, missed release cleanup after a 200 ms sleep, and azimuth-to-orientation conversion. The confidence-specific class adds palm/bad-release tests and sticky-finger timeout behavior.

The PTP tests add button-type property validation and click/left/right button event assertions. The hybrid touchpad non-touch-data test emits a large multi-report contact sequence where button state is only present in the initial report and verifies that the kernel does not release buttons in the middle of a logical frame.

Most concrete device classes do not add new tests. They supply descriptors for vendors including 3M, ActionStar, ASUS, Atmel, Cando, CVTouch, Cypress, eGalax, Elo, FlatFrog, FocalTech, LG, Lumio, Nexio, PixArt, Quanta, Sitronix, Smart, Zytronic, Elan, Dell, Synaptics, N-Trig, Sharp, and others. `TestActionStar_2101_1011` adds a special raw report sequence regression for an in-range release ordering issue.

## Dependencies

- Relative `.base` provides `KernelModule`, `UHIDTestDevice`, and `BaseTestCase.TestUhid`.
- `hidtools.hut.HUT` maps HID usage pages and usage IDs to names for descriptor validation.
- `hidtools.util.BusType` supplies USB and I2C bus constants used in `input_info`.
- `libevdev` provides event codes, input properties, slot/value access, and `InputEvent` comparisons.
- `pytest` supplies test discovery, fixtures inherited from the base harness, and `skip_if_uhdev` marks for descriptor-conditional tests.
- `time.sleep()` is used for kernel timeout behavior such as missed release and sticky-finger cleanup.
- The runtime environment needs UHID support, evdev access, and the `hid-multitouch` kernel module.

## Integration Points

The main integration boundary is the hid-tools UHID testing stack. `Digitizer` and `PTP` create HID reports from descriptors and object attributes, inject them into UHID, and observe the kernel-generated evdev nodes. The tests validate the kernel driver's public evdev contract: `BTN_TOUCH`, `BTN_LEFT`, `BTN_RIGHT`, multitouch slots, tracking IDs, position axes, tool axes, distance, orientation, tool type, and input properties.

Feature-report handling integrates with kernel probe and mode negotiation. `get_report()` makes `Contact Max` readable to the driver; `set_report()` allows the driver to select the active touch application through `Inputmode`. Device identity integration is via `input_info`, which lets the kernel apply HID ID-specific quirks to the synthetic device.

The descriptor matrix also integrates with the kernel's internal quirk table indirectly. The Python-side `quirks` metadata is not the driver implementation; it documents and adapts expected slot/release behavior so shared assertions match each device's expected kernel path.

## Risks

- The report descriptors are large opaque hex strings. Small transcription errors can silently change parsed fields, report IDs, feature reports, or evdev node selection.
- The expected behavior is tightly coupled to Linux kernel `hid-multitouch` behavior, including quirks and timeout values. Kernel changes can make tests fail even if hid-tools report generation is unchanged.
- Tests using `time.sleep(0.2)` assume the kernel cleanup timers fire within that window; slow or heavily loaded systems may be flaky.
- Slot expectations depend on quirk metadata. Missing or stale quirk annotations can cause failures that look like kernel regressions but are test-model mismatches.
- `set_report()` has explicit compatibility logic for devices with multiple `Inputmode` fields; simplifying it could hide or break regressions around mode negotiation.
- `SmartTechDigitizer.match_evdev_rule()` depends on an evdev resolution heuristic to pick the correct node among multiple touchscreen collections.
- Some tests are conditionally skipped by descriptor capabilities; changing descriptor fields can expand or shrink executed coverage unexpectedly.

## Test/Build Signals

The principal signal is running this file through the HID selftest pytest harness with UHID and evdev privileges, for example targeting `tools/testing/selftests/hid/tests/test_multitouch.py` in a kernel selftest environment. Passing tests indicate that synthetic HID descriptors bind to `hid-multitouch`, feature negotiation works, evdev nodes are created with the expected slot counts and properties, and common touch/reporting paths match kernel expectations.

High-value failures include creation failures, slot count mismatches, missing `BTN_TOUCH` transitions, unexpected tracking IDs, wrong coordinate axes, missing button events, timeout cleanup failures, or incorrect palm/hover/orientation behavior. Build prerequisites include Python dependencies for hid-tools, python-libevdev, pytest, access to `/dev/uhid` and evdev devices, and the ability to load or use `hid-multitouch`.
