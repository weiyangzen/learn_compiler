# Research: sources/linux/tools/usb/hcd-tests.sh

## Purpose

`hcd-tests.sh` is a long-running host-controller stress wrapper around `./testusb`. It sequences control, bulk, isochronous, halt, unlink, and loopback-oriented usbtest cases.

## Important APIs/Data Structures

The shell API is the command-line list of test types and the `DEVICE` environment variable. Internal state is `TYPES`, `COUNT`, `BUFLEN`, `TEST_ARGS`, and `CONFIG`; `do_test()` and `check_config()` are the main helpers.

## Control Flow

The script chooses all recognized devices unless `DEVICE` is set, expands default test types when no arguments are supplied, and loops forever. For each type, it resets transfer defaults, selects `testusb -t` case numbers and size/count arguments, and exits on the first failing `testusb` invocation.

## Dependencies

It depends on the local `testusb` executable, a shell with integer declarations, usbtest-capable firmware or gadgets, and optionally `DEVICE` pointing at a specific `/dev/bus/usb` node.

## Integration Points

It is an orchestration layer for `testusb.c` and the kernel `usbtest` driver. The configuration checks encode assumptions about sink/source and loopback gadget configurations.

## Risks

The loop is intentionally unbounded, failed stderr from `testusb` is hidden by `2>/dev/null`, and configuration detection is manual rather than sysfs-driven. The script uses `declare -i`, so it expects a shell compatible with that construct despite the `/bin/sh` shebang.

## Test/Build Signals

Build is not applicable. Runtime success is continuous printed progress by test case and no `FAIL` line; a failure exits immediately with status 1.
