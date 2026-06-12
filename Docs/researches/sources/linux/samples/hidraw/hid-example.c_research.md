# Research: sources/linux/samples/hidraw/hid-example.c

## Purpose

Userspace hidraw example showing descriptor queries, raw identity queries, feature reports, write, and read operations against `/dev/hidraw*`.

## Important APIs and Data Structures

Uses hidraw ioctls `HIDIOCGRDESCSIZE`, `HIDIOCGRDESC`, `HIDIOCGRAWNAME`, `HIDIOCGRAWPHYS`, `HIDIOCGRAWINFO`, `HIDIOCSFEATURE`, and `HIDIOCGFEATURE`, plus nonblocking `open()`, `read()`, and `write()`.

## Control Flow

Main opens the selected hidraw device, queries and prints descriptor/name/phys/info, sends and retrieves a feature report with report id 9, writes a small output report, attempts a nonblocking read, closes, and exits.

## Dependencies

Depends on userspace hidraw/input headers, a hidraw device node with suitable permissions, and optional fallback ioctl definitions for older headers.

## Integration Points

Built by the hidraw sample Makefile as `hid-example`; serves as a starting point for applications that talk directly to hidraw devices.

## Risks

Hard-coded report ids and payloads are not valid for every device; nonblocking read commonly returns `EAGAIN`; real applications should discover devices via udev rather than defaulting to `/dev/hidraw0`.

## Test and Build Signals

Build with installed headers. Runtime signals are printed descriptor and raw info, expected feature/report success or device-specific errors, and no crash on unsupported operations.
