# Research: sources/linux/drivers/usb/serial/ftdi_sio_ids.h

## Purpose
This header is the FTDI USB-serial driver's device-ID catalog. It defines vendor IDs and product IDs for original FTDI chips and a large set of third-party products that expose FTDI USB serial converters, so the companion FTDI driver can build its USB match table without embedding hundreds of numeric constants inline.

## Important APIs and Data Structures
The file exports preprocessor constants only. `FTDI_VID` names the canonical FTDI vendor ID, while chip-family PIDs such as `FTDI_8U232AM_PID`, `FTDI_8U2232C_PID`, `FTDI_4232H_PID`, `FTDI_232H_PID`, `FTDI_FTX_PID`, and HP/HA-series PIDs identify FTDI devices. It also defines alternate vendor namespaces such as `XSENS_VID`, `FTDI_ELV_VID`, `BRAINBOXES_VID`, `UBLOX_VID`, and others, each paired with product-specific PID macros. Range-style Matrix Orbital macros enumerate many contiguous PIDs explicitly.

## Control Flow
There is no executable control flow. The effective flow is compile-time inclusion: the FTDI driver includes this header, references selected macros in `USB_DEVICE()` or related match-table entries, and the USB core later uses those constants during runtime device matching.

## Dependencies
The header has no includes and depends only on the C preprocessor. Semantically it depends on the USB serial FTDI driver's match table consuming these macros and on the kernel USB device-id machinery interpreting the resulting vendor/product pairs.

## Integration Points
The primary integration point is the FTDI USB serial driver source that translates these constants into module aliases and USB match rows. The identifiers also serve as a shared maintenance vocabulary for patches adding device support, because device additions should be made here and then referenced by the driver table.

## Risks
The file is easy to break through duplicate, stale, or numerically misplaced constants because it is a large hand-maintained table. The comments explicitly ask for numerical sorting within areas, but the compiler will not enforce that. A wrong VID/PID can bind the FTDI driver to an unrelated device or fail to bind a supported converter. Duplicate macro definitions are visible in the file, so warning policy and include order matter when maintaining it.

## Test and Build Signals
Build signals are preprocessor and compiler diagnostics from any driver including this header, especially duplicate macro warnings or undefined macro references in match tables. Runtime signals are USB modalias generation and successful binding of known FTDI-based devices to the FTDI serial driver. Regression testing should include `modinfo` alias inspection and plug-in tests for representative original FTDI, third-party FTDI-VID, and alternate-VID devices.
