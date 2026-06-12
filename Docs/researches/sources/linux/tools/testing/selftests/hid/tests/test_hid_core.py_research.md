# Research: sources/linux/tools/testing/selftests/hid/tests/test_hid_core.py

## Purpose

This file contains a single generic HID core regression test for a pathological mouse report descriptor with a deeply nested collection tree. Its purpose is to exercise `hid-core.c` collection-stack reallocation during descriptor parsing, specifically the behavior described by the kernel patch note `HID: core: replace the collection tree pointers with indices`.

The test is intentionally a negative/smoke test: it does not assert user-visible input events. If descriptor registration completes and the kernel does not crash, the test has served its role, though the file comments explicitly note that a pass cannot prove the original bug is absent.

## Important APIs/Data Structures

- `TestCollectionOverflow` derives from `base.BaseTestCase.TestUhid`, the HID selftest base that creates and manages a UHID device for the test case.
- `create_device()` builds a raw `report_descriptor` list and returns `base.UHIDTestDevice(name=None, rdesc=report_descriptor, application="Mouse")`.
- The descriptor describes a Generic Desktop Mouse with nested Application, Logical, and Physical collections, three button bits, X/Y relative axes, a resolution multiplier feature report, and a wheel input report.
- `test_rdesc()` is a deliberately empty pytest test body. The observable behavior is in fixture/device setup rather than in assertions.

## Control Flow

Pytest instantiates `TestCollectionOverflow` through the `TestUhid` base. During setup, `create_device()` returns the synthetic UHID mouse device and the base layer registers it with the kernel using the descriptor in the file. Once setup succeeds, `test_rdesc()` executes `pass`.

The important control path is therefore descriptor parsing before the test body. The nested `0xa1` collection entries force the HID parser to grow or reallocate its internal collection stack; the matching `0xc0` entries close the nested collections after the button, axis, feature, and wheel definitions.

## Dependencies

- Local relative import `.base` supplies `BaseTestCase.TestUhid` and `UHIDTestDevice`.
- Python `logging` creates a `hidtools.test.hid` logger, though this file does not emit log messages directly.
- Runtime success depends on the kernel UHID path and HID parser accepting the synthetic descriptor.

## Integration Points

This test integrates with the HID selftest harness by providing a `create_device()` method expected by `base.BaseTestCase.TestUhid`. It targets kernel HID core descriptor parsing rather than a specific HID driver. The `application="Mouse"` argument guides the helper layer toward the mouse application collection when constructing or locating the virtual device.

Because the test body is empty, failures will generally appear as setup failures, kernel warnings/oopses, UHID registration failures, or pytest fixture failures rather than assertion failures.

## Risks

- The test has weak positive evidence: a successful run only proves that the tested setup did not crash in that execution.
- Descriptor edits can easily reduce nesting depth or alter collection balance, undermining the regression target without making the test fail explicitly.
- The descriptor includes feature and wheel items even though no input events are asserted, so unrelated helper changes around report IDs or application selection could affect setup.
- Since this is a kernel-facing smoke test, failures may be environment-sensitive and may require kernel logs to diagnose.

## Test/Build Signals

- Primary signal: pytest can collect and run `TestCollectionOverflow::test_rdesc` without UHID setup failure or kernel crash.
- There are no expected libevdev events and no assertions inside the test body.
- Useful focused command from the selftests HID environment: `pytest tools/testing/selftests/hid/tests/test_hid_core.py`.
- Build/runtime prerequisites are the HID selftest Python stack, UHID access, and a kernel with the relevant HID core code under test.
