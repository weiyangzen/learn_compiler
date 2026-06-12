# Research: sources/linux/drivers/usb/usbip/usbip_common.c

## Purpose
This file provides the shared USB/IP core implementation: debug controls, packet dumping, TCP receive helper, USB/IP PDU packing/unpacking, endian conversion, isochronous descriptor handling, transfer-buffer receive, and core module init/exit.

## Important APIs and Data Structures
Exported symbols include `usbip_debug_flag`, `dev_attr_usbip_debug`, `usbip_dump_urb()`, `usbip_dump_header()`, `usbip_recv()`, `usbip_pack_pdu()`, `usbip_header_correct_endian()`, `usbip_alloc_iso_desc_pdu()`, `usbip_recv_iso()`, `usbip_pad_iso()`, and `usbip_recv_xbuff()`. It maps kernel `URB_*` flags to stable `USBIP_URB_*` wire flags.

## Control Flow
USB/IP senders call `usbip_pack_pdu()` to copy URB state into a protocol header and then `usbip_header_correct_endian()` before transmission. Receivers reverse endian conversion and unpack the header into URBs. `usbip_recv()` reads exact byte counts from sockets with `MSG_WAITALL`. Isochronous helpers transmit compact packet descriptors and restore packet padding after receive. Module init creates the shared event-handler workqueue via `usbip_init_eh()`.

## Dependencies
The file depends on kernel sockets, byte-order helpers, module parameters, USB URB structures, scatterlists, KCOV-aware common headers, and the UAPI USB/IP protocol definitions.

## Integration Points
All role drivers use this file: host RX/TX, VHCI RX/TX, and VUDC transfer paths. The exported debug attribute is included in host and VHCI sysfs groups.

## Risks
Wire data directly affects URB lengths and iso descriptors; the code contains explicit clamps and range checks for crafted packet counts, actual lengths, and padding offsets. Event constants differ by role, and wrong event selection can trigger inappropriate recovery. The source snapshot shows duplicated or malformed braces/assignments around debug and iso endian code, which are build risks in this corpus.

## Test and Build Signals
Build signals include exported symbols resolving for all USB/IP modules. Runtime signals include exact-size socket receives, correct endian round trips, matching transfer lengths for iso descriptors, safe rejection of malformed packets, and functional `usbip_debug` sysfs/module-parameter updates.
