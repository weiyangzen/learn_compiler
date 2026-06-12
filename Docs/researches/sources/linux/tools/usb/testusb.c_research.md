# Research: sources/linux/tools/usb/testusb.c

## Purpose

`testusb.c` is the user-space driver for kernel `usbtest` ioctls. It discovers known USB test devices and asks the kernel driver to run numbered transfer/control tests.

## Important APIs/Data Structures

`struct usbtest_param` and `USBTEST_REQUEST` define the ioctl contract. `struct testdev` stores discovered device path, interface number, speed, selected test, loop flag, and ioctl parameters.

## Control Flow

`main()` parses size/count/scatterlist/test/device options, discovers devices under `/dev/bus/usb` with `ftw()`, and either runs one device directly or creates one thread per discovered test device. `handle_testdev()` opens the device, reads speed, loops over test cases, and sends `USBDEVFS_IOCTL` requests.

## Dependencies

It depends on pthreads, `linux/usbdevice_fs.h`, USB device nodes, the kernel usbtest driver, and descriptor knowledge for known test gadget or firmware IDs.

## Integration Points

It is invoked directly or by `hcd-tests.sh`; it integrates with `/dev/bus/usb` and the kernel's usbfs ioctl forwarding to an interface driver.

## Risks

Device recognition is based on hard-coded VID/PID and descriptor heuristics. Errors from individual threaded tests are printed but not accumulated into a final failing exit for multi-device mode. Direct `-D` on an unrecognized device may only exercise control tests.

## Test/Build Signals

The source includes a compile hint using `-lpthread`. Runtime signals are per-test duration lines, skipped `EOPNOTSUPP` cases, and no printed ioctl error lines for required tests.
