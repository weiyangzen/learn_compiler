# Research: sources/linux/tools/testing/selftests/media_tests/media_device_open.c

## Purpose
This utility opens a user-specified media controller device once, issues `MEDIA_IOC_DEVICE_INFO`, prints the model/driver or error, and exits. It is intended for looped use during driver bind/unbind races.

## Important APIs/Data Structures
It parses `-d /dev/mediaX`, opens the path with `O_RDWR`, and uses `struct media_device_info` with `ioctl(fd, MEDIA_IOC_DEVICE_INFO, &mdi)`. It uses `ksft_exit_skip()` when not run as root.

## Control Flow
`main()` validates arguments, copies the device path safely into a fixed buffer, skips if `getuid() != 0`, opens the media device, performs one ioctl, prints either errno or `mdi.model`/`mdi.driver`, then exits without an explicit close.

## Dependencies
It depends on `<linux/media.h>`, a media controller device node, root permissions, and the kselftest header for skip behavior.

## Integration Points
`open_loop_test.sh` invokes this binary repeatedly against a media node while other scripts bind/unbind drivers. It targets media devnode unregister and cdev lifetime regressions.

## Risks
The program treats open failure as process exit `-1`, not a kselftest skip, because it is a manual utility. It does not close `fd` explicitly, relying on process exit. It only covers one ioctl per invocation.

## Test/Build Signals
Build produces `media_device_open`. Runtime success prints `Media device model ... driver ...`; ioctl/open errors print errno text. Kernel regressions are detected by dmesg inspection during loops.
