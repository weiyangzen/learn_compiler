# Research: sources/linux/tools/testing/selftests/hid/tests/test_wacom_generic.py

## Purpose

`test_wacom_generic.py` tests the Wacom driver's generic HID descriptor code path for devices not handled by explicit device-table logic. It emulates Wacom pen, pad, heartbeat, feature-report, and touch devices and verifies naming, physical unit metadata, evdev properties, stylus events, pad events, heartbeat silence, and multitouch confidence handling.

## Important APIs and Data Structures

- `KERNEL_MODULE = base.KernelModule("wacom", "wacom")` declares the module under test.
- `ProximityState` models out-of-proximity, in-proximity, and in-range states and fills `inrange`/`wacomsense` report fields.
- `Buttons`, `ToolID`, and `ReportData` hold report values for stylus buttons, transducer identity, and dynamic HID report fields.
- `PhysRange` describes expected HID physical unit ranges and validates parsed descriptor fields through `contains()`.
- `BaseTablet` extends `base.UHIDTestDevice`, creates pen, heartbeat, pad, and offset feature reports, filters Wacom evdev nodes by application, and services feature `GET_REPORT` requests for tablet offsets.
- `OpaqueTablet`, `OpaqueCTLTablet`, and `PTHX60_Pen` define different report descriptor families.
- `TestDTH2452Tablet` uses `test_multitouch.Digitizer` and touch objects to validate Wacom touch confidence semantics.

## Control Flow

For pen tests, pytest instantiates a concrete tablet, the base UHID fixture loads the `wacom` module, and test methods send reports via helper methods such as `event()`, `event_heartbeat()`, and `event_pad()`. `sync_and_assert_events()` reads evdev events, appends an expected sync event when appropriate, and compares actual kernel output either strictly or as an inclusion check.

Descriptor tests walk input, feature, and output reports through `get_usages()` and assert that usages requiring physical dimensions have the expected units and ranges. PTH-X60 tests run against several imported Wacom descriptors through a parametrized class fixture. Touch tests synthesize contact timelines and check multitouch slot state as confidence and tipswitch flags change.

## Dependencies

The file depends on Wacom descriptors imported from `.descriptors_wacom`, the local base UHID test framework, `test_multitouch`, `pytest`, `libevdev`, `attr`, `hidtools.hut.HUT`, and `hidtools.hid.HidUnit`. Runtime dependencies include the kernel `wacom` module, UHID, evdev, and the HID parser.

## Integration Points

The suite integrates directly with the Wacom kernel driver through vendor/product IDs, Wacom-specific HID usages, feature report handling, and driver-created evdev node names. It also shares multitouch helpers with other HID tests and uses the same base test assertions and debug-report plumbing as the broader HID selftest suite.

## Risks

The generic Wacom path depends heavily on descriptor metadata. Unit, physical range, report ID, application collection, and feature report changes can alter driver behavior or select a different evdev node. Some tests intentionally mark descriptor physical validation as expected failure for documented PTH-X60 errata, so removing the xfail without fixing the underlying descriptor expectations would produce noisy failures. Touch confidence tests depend on slot allocation details and can expose regressions in state cleanup across contact loss/gain transitions.

## Test/Build Signals

Pass signals include expected evdev events for pen contact/release, barrel button transitions, no events from heartbeat reports, correctly rotated pad ring events, correct `INPUT_PROP_POINTER` or `INPUT_PROP_DIRECT` properties, and stable multitouch slot tracking. Build/test readiness requires Python HID tools, `libevdev`, UHID access, and a loadable `wacom` module. Failure diagnostics are usually emitted through `debug_reports()` and pytest assertion diffs.
