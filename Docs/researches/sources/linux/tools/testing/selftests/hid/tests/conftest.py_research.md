# Research: sources/linux/tools/testing/selftests/hid/tests/conftest.py

## Purpose

`tests/conftest.py` configures pytest behavior for the HID Python selftests. It enforces a minimum hid-tools version, manages session-wide udev rule and resource-limit setup, optionally starts a private udev daemon, registers custom markers, and generates dynamic parameters for tests that iterate installed HID kernel modules.

## Important APIs/Data Structures

- `hidtools_version_check()` requires hid-tools version `0.12` or newer.
- `udev_rules_session_setup()` holds the session-level `HIDTestUdevRule` context.
- `setup_rlimit()` disables core dumps by setting `RLIMIT_CORE` to zero.
- `start_udevd()` starts `/usr/lib/systemd/systemd-udevd` when pytest receives `--udevd`.
- `pytest_configure()` declares the `skip_if_uhdev(condition, message)` marker.
- `pytest_generate_tests()` builds `usbVidPid` parameters from `modinfo` HID modaliases.
- `pytest_addoption()` registers `--udevd`.

## Control Flow

Autouse fixtures run before tests: version probing can skip immediately, the udev-rule context is entered for the session, core dumps are disabled, and udevd is started if requested. During collection, `pytest_generate_tests()` checks whether a test requests `usbVidPid`; if so, it scans `/lib/modules/<release>/kernel/drivers/hid/*.ko`, runs `modinfo`, parses USB HID vendor/product aliases, and parametrizes the test with module name and ids.

## Dependencies

The file depends on pytest, packaging's `Version`, platform, resource, subprocess, pathlib, installed kernel modules, `modinfo`, hid-tools, and `HIDTestUdevRule` from `base.py`. The optional udevd path is systemd-specific.

## Integration Points

The shell runner passes `--udevd`, activating `start_udevd()`. Device tests use the registered `skip_if_uhdev` marker through the base fixture. Any tests with a `usbVidPid` fixture name receive module-derived parameters automatically. `HIDTestUdevRule` coordination here pairs with per-test contexts in `base.py`.

## Risks

The hid-tools version check skips on any exception, including import failures and unexpected package metadata errors. Dynamic module scanning assumes `.ko` files are directly under the HID drivers directory and that `modinfo` is available. The hard-coded systemd-udevd path can fail on non-systemd layouts. Starting another udev daemon may not be appropriate outside the intended selftest environment.

## Test/Build Signals

Signals include pytest collection without unknown marker warnings, skip output when hid-tools is too old or unavailable, a running/stopped udevd around the session when requested, generated `usbVidPid` test ids, and no core files from crashing tests.
