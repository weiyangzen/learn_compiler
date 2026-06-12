# Research: sources/linux/tools/testing/selftests/hid/hidraw.c

## Purpose

`hidraw.c` is a kselftest binary that validates userspace hidraw behavior against a synthetic UHID device. It checks raw input delivery, write-to-device output delivery, revoke semantics, report descriptor queries, raw info/name/phys/uniq ioctls, feature/input/output report ioctls, and ioctl validation for malformed command numbers, types, sizes, and directions.

## Important APIs/Data Structures

- `FIXTURE(hidraw)` owns a `struct uhid_device` and an open hidraw fd.
- `HIDIOCREVOKE` is locally defined for older headers and is tested as the access revocation operation.
- `close_hidraw()` and the fixture setup/teardown wrap hidraw fd lifetime around the shared UHID harness.
- Test cases use UAPI ioctls including `HIDIOCGRDESCSIZE`, `HIDIOCGRDESC`, `HIDIOCGRAWINFO`, `HIDIOCGFEATURE`, `HIDIOCSFEATURE`, `HIDIOCGINPUT`, `HIDIOCSINPUT`, `HIDIOCGOUTPUT`, `HIDIOCSOUTPUT`, `HIDIOCGRAWNAME`, `HIDIOCGRAWPHYS`, and `HIDIOCGRAWUNIQ`.

## Control Flow

Fixture setup creates a USB UHID device with the shared descriptor and opens the matching hidraw node. Basic event tests inject reports via `uhid_send_event()` and read them from hidraw. Revoke tests call `HIDIOCREVOKE`, then verify that read, write, poll, and ioctl paths fail or report hangup as expected. Descriptor and info tests issue ioctl requests and validate returned sizes, bus/vendor/product ids, descriptor bytes, or strings.

Feature, input, and output report tests exercise both valid and invalid report numbers. The shared UHID event loop answers report requests, while output report writes are observed through `output_report` and `uhid_output_cond`. Invalid ioctl tests intentionally construct unsupported numbers, types, or directions to validate the kernel's hidraw ioctl gatekeeping.

## Dependencies

The file depends on `hid_common.h`, Linux hidraw and input UAPI headers, the kselftest harness, `/dev/uhid`, hidraw device nodes, sysfs discovery, pthread synchronization, and a kernel with `HIDIOCREVOKE` behavior even when the build headers do not yet define it.

## Integration Points

This test complements `hid_bpf.c` by validating the baseline hidraw ABI without BPF callbacks. It uses the same report descriptor and UHID report-reply behavior that the BPF tests depend on, so failures here can explain BPF test failures that are actually hidraw or UHID harness problems.

## Risks

Exact errno and ioctl behavior can vary if hidraw UAPI semantics change. Nonblocking hidraw reads are expected to return failure when no data is queued. Poll/revoke and condition-wait tests depend on timing and correct UHID event dispatch. Invalid ioctl tests are intentionally broad and can be sensitive to newly allocated hidraw ioctl numbers.

## Test/Build Signals

The build signal is a successful C kselftest build with current hidraw headers. Runtime signal is all `TEST_F(hidraw, ...)` cases passing, especially the revoke cases, descriptor size/content checks, raw info ids matching the fixture VID/PID, feature report values from `feature_data`, and expected failures for invalid report numbers and ioctl encodings.
