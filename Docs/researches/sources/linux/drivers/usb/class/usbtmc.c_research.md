# Research: sources/linux/drivers/usb/class/usbtmc.c

## Purpose
This file implements the USB Test and Measurement Class character driver. It binds USBTMC/USB488 interfaces, exposes `/dev/usbtmcN`, supports read/write message transfers, status byte and SRQ handling, abort/clear/reset recovery, sysfs capability attributes, poll/fasync notification, and suspend/reset coordination.

## Important APIs and Data Structures
The central objects are `struct usbtmc_device_data` for per-interface state and `struct usbtmc_file_data` for per-open transfer policy, timeouts, tags, and in-flight I/O state. The user ABI is the file-operations table `fops` plus ioctl handlers under `usbtmc_ioctl()`. USB integration uses `usbtmc_driver`, `usbtmc_class`, endpoint addresses, bulk/interrupt URBs, and sysfs attributes generated from device capabilities.

## Control Flow
Probe validates interface class/subclass/protocol, discovers bulk-in, bulk-out, and optional interrupt-in endpoints, queries device capabilities, registers a USB class device, and arms interrupt URBs for USB488 notifications. Open allocates file state and increments the device kref. Reads send `DEV_DEP_MSG_IN` requests and collect bulk-in data until transfer size, EOM, termchar, timeout, or error. Writes frame bulk-out headers and payloads, track bTags, and report result state. Ioctls route to abort, clear, trigger, status byte, timeout, termchar, indicator, and generic read/write helpers. Disconnect marks the device disconnected, deregisters the minor, kills URBs, and releases the kref after open files drain.

## Dependencies
The driver depends on USB core, usb class/minor registration, URB submission/completion, wait queues, mutexes, krefs, fasync, poll, copy_to/from_user, and UAPI definitions from the USBTMC header set. It also relies on endpoint descriptors and USB control requests defined by the USBTMC and USB488 specifications.

## Integration Points
It is selected from the USB class driver area and registers through `module_usb_driver()`. Userspace instruments interact through `/dev/usbtmcN`, sysfs capability files, and USBTMC ioctl numbers. The driver coordinates with USB core reset/suspend callbacks via `pre_reset`, `post_reset`, `suspend`, and `resume`, and with usbfs only through normal USB interface ownership rules.

## Risks
The transfer protocol is stateful: bTag reuse, abort recovery, clear recovery, SRQ status, and timeout cancellation must remain synchronized across interrupt and bulk paths. Long user buffers are split into USBTMC packets, so partial write/read accounting is sensitive to URB completion status. Device firmware quirks can expose stalled endpoints or malformed capabilities. The local source has many recovery paths and lock transitions, so races around disconnect, reset, and open-file cleanup are primary maintenance risks.

## Test and Build Signals
Build signals include successful compilation with USB class support and availability of USBTMC UAPI constants. Runtime signals include `/dev/usbtmcN` creation, readable capability sysfs files, successful SCPI-style read/write exchanges, working `USB488_IOCTL_READ_STB`/SRQ polling on USB488 devices, clean behavior through cable disconnect, suspend/resume, endpoint halt clearing, and abort/clear ioctls completing without leaked URBs.
