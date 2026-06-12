# Research: sources/linux/tools/testing/selftests/media_tests/regression_test.txt

## Purpose
This document describes manual regression procedures for Media Controller API register, ioctl, syscall, and unregister paths, especially historical use-after-free issues involving `media_device`, `media_devnode`, and `cdev` objects.

## Important APIs/Data Structures
The procedures use `media_device_test`, `open_loop_test.sh`, `bind_unbind_sample.sh`, `/dev/mediaX`, media ioctls such as `MEDIA_IOC_DEVICE_INFO`, driver `bind`/`unbind`, `rmmod`, `modprobe`, and dmesg/KASAN observations.

## Control Flow
The document instructs users to build the media tests, run `media_device_test -d /dev/mediaX` while unbinding/removing devices, run multiple `open_loop_test.sh` instances against possible media node numbers, and run a customized bind/unbind script. Users then inspect dmesg for UAF or locking errors.

## Dependencies
It depends on suitable media hardware, drivers that expose media controller devices, root permissions, optional KASAN-enabled kernels, and manual customization of bind/unbind scripts.

## Integration Points
This is the procedural glue tying together the media C utilities and shell samples. It explains how to create races that the standalone binaries do not automatically orchestrate.

## Risks
The instructions are manual and hardware-specific, so results can be non-reproducible. The text references copying a `bind_unbind_sample.txt`, while the listed sample file is a shell script, so naming may be stale. Pass/fail relies on dmesg interpretation.

## Test/Build Signals
Build signal is successful `make` in `tools/testing/selftests/media_tests`. Runtime success is absence of use-after-free, Oops, or mutex errors in dmesg while the utilities continue through device removal/recreation.
