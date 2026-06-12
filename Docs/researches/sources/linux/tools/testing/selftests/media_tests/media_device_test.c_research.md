# Research: sources/linux/tools/testing/selftests/media_tests/media_device_test.c

## Purpose
This utility holds a media controller device open and repeatedly calls `MEDIA_IOC_DEVICE_INFO` while the device or driver is removed. It is designed to expose media devnode, cdev, and ioctl lifetime use-after-free regressions.

## Important APIs/Data Structures
It parses `-d /dev/mediaX`, opens the device with `O_RDWR`, uses `struct media_device_info`, and calls `ioctl(fd, MEDIA_IOC_DEVICE_INFO, &mdi)` in a timed loop. It seeds `rand()` from `time(NULL)` and uses the random value as the iteration count.

## Control Flow
After argument parsing and root check, the program opens the media device, prints a note instructing users to remove/unbind the device and inspect dmesg, then loops once every 10 seconds until the random counter reaches zero. Each iteration prints either ioctl errno or model/driver/count.

## Dependencies
It depends on media controller kernel headers, a real `/dev/media*` device, root permissions, and external hardware/driver removal to stress the race.

## Integration Points
It is one of the generated media test binaries and is referenced by `regression_test.txt` for cdev use-after-free validation.

## Risks
The iteration count can be very large, making runtime unpredictable. There is no automated dmesg scanning or kselftest pass/fail criterion beyond process behavior. Device removal may be hardware-specific.

## Test/Build Signals
Build success creates `media_device_test`. Runtime output should continue or report ioctl errors without kernel Oops/KASAN reports; pass/fail is determined by manual dmesg review.
