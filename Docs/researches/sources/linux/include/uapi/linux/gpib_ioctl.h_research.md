# Research: sources/linux/include/uapi/linux/gpib_ioctl.h

## Purpose
This header defines the ioctl ABI for Linux GPIB devices. It supplies command numbers and payload structs for board selection, device open/close, read/write, serial poll, EOS configuration, wait, online state, PCI/path selection, addressing, and service request operations.

## Important APIs and Data Structures
The payloads include `gpib_board_type_ioctl`, `gpib_read_write_ioctl`, `gpib_open_dev_ioctl`, `gpib_close_dev_ioctl`, `gpib_serial_poll_ioctl`, `gpib_eos_ioctl`, `gpib_wait_ioctl`, `gpib_online_ioctl`, `gpib_spoll_bytes_ioctl`, `gpib_board_info_ioctl`, `gpib_select_pci_ioctl`, `gpib_ppoll_config_ioctl`, `gpib_pad_ioctl`, `gpib_sad_ioctl`, `gpib_select_device_path_ioctl`, and `gpib_request_service2`. `enum gpib_ioctl` assigns ioctl numbers under `GPIB_CODE`.

## Control Flow
User space opens a GPIB device node, selects or configures a board/device, issues read/write ioctl payloads, polls or waits for status/events, and adjusts EOS, addressing, online, or service-request state as needed.

## Dependencies
It includes `<asm/ioctl.h>` and `<linux/types.h>` for ioctl encoding and fixed-width payload fields.

## Integration Points
The file integrates with the constants in `gpib.h` and with GPIB character-device drivers implementing the ioctl switch. It is the ABI used by libgpib-style applications.

## Risks
Pointer-bearing read/write structures require careful 32/64-bit compatibility handling. Incorrect address, EOS, or timeout fields can make bus operations hang or target the wrong device. Ioctl numbers are fixed ABI.

## Test and Build Signals
Build signals are successful compilation of GPIB tools and driver ioctl handlers. Runtime signals include board info queries, device open/close cycles, successful transfers, serial-poll results, and waits returning requested status bits.
