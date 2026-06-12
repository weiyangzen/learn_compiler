# Research: sources/linux/tools/testing/selftests/hid/run-hid-tools-tests.sh

## Purpose

`run-hid-tools-tests.sh` is the shell entry point for the Python hid-tools based HID selftests. It performs dependency checks, emits TAP stream metadata, and launches pytest against the selected HID test target.

## Important APIs/Data Structures

- `KSELFTEST_SKIP_TEST=4` is the kselftest skip exit code used when required runtime dependencies are missing.
- `TARGET=${TARGET:=.}` selects either all tests under `./tests` or a narrower subpath supplied by the environment.
- `PYTEST_XDIST` is passed through so callers can opt into pytest-xdist options.
- `--tap-stream` requests TAP output through `pytest_tap`.
- `--udevd` asks the pytest configuration to start a local `systemd-udevd` process for the test session.

## Control Flow

The script checks for `python3`, then imports `pytest`, `pytest_tap`, and `hidtools` in separate Python probes. Each missing dependency prints a skip line and exits with code 4. If all checks pass, it prints `TAP version 13` and executes `python3 -u -m pytest $PYTEST_XDIST ./tests/$TARGET --tap-stream --udevd`.

## Dependencies

The script depends on POSIX `/bin/sh`, Python 3, pytest, pytest-tap, hid-tools, and the local `tests/` package. The pytest run then depends on root permissions, UHID, evdev, pyudev, libevdev, systemd-udevd, and any kernel modules or HID-BPF tools required by individual tests.

## Integration Points

This script is the bridge from kselftest shell execution into the Python HID test suite. Its `--udevd` option integrates with `tests/conftest.py`, whose `start_udevd()` fixture starts and stops `/usr/lib/systemd/systemd-udevd`. The `TARGET` environment variable lets wrapper scripts run a single Python test module.

## Risks

Dependency probes only verify importability, not minimum versions; the version gate is handled later by pytest. The fixed udevd path may not match every distribution. Unquoted `$PYTEST_XDIST` and `$TARGET` are conventional for test wrappers but assume controlled inputs. Starting udevd inside the test run can conflict with host service expectations if run outside a selftest environment.

## Test/Build Signals

A skip signal is a printed `[SKIP]` line and exit code 4. A runtime signal is TAP version output followed by pytest TAP stream results. Build is not relevant for the shell file itself, but it must be executable or invoked by a wrapper that runs it through `sh`.
