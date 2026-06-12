# Research: sources/linux/drivers/media/usb/dvb-usb-v2/usb_urb.c

## Purpose
This file provides generic DVB USB v2 bulk and isochronous URB allocation, submission, completion, reconfiguration, and teardown for streaming data.

## Important APIs/Data Structures
Public APIs are `usb_urb_initv2()`, `usb_urb_submitv2()`, `usb_urb_killv2()`, `usb_urb_reconfig()`, and `usb_urb_exitv2()`. They operate on `struct usb_data_stream` and `struct usb_data_stream_properties`, using `urb_list`, `buf_list`, counters, flags, and the stream completion callback. Internal helpers allocate/free buffers and bulk/isoc URBs.

## Control Flow
Initialization copies properties, validates the stream callback, allocates buffers sized for bulk or isoc mode, then allocates matching URBs. Submission optionally reconfigures URBs, then submits each initialized URB. Completion ignores normal/timeout statuses, dispatches received bulk data or each successful isoc frame to `stream->complete()`, resets isoc descriptors, and resubmits the URB. Kill and exit stop URBs and free buffers.

## Dependencies
It depends on `dvb_usb_common.h`, Linux USB URB APIs, kernel allocation, and device logging. The stream callback is supplied by the DVB USB core or device-specific adapter.

## Integration Points
DVB USB v2 device properties choose bulk/isoc stream geometry. Device drivers such as MXL111SF, LME2510, RTL28xxU, and ZD1301 rely on this library for transport stream URB handling.

## Risks
Completion resubmits URBs unconditionally for supported endpoint types after callback dispatch; callback code must tolerate interrupt context. Reconfiguration refuses larger buffer requirements than initially allocated. Partial allocation failures must free already allocated URBs/buffers correctly.

## Test/Build Signals
Build requires USB and DVB USB common structures. Runtime signals include successful stream start/stop, no URB leaks across reconfiguration, correct bulk and isoc data delivery, and graceful behavior on disconnect statuses `-ECONNRESET`, `-ENOENT`, and `-ESHUTDOWN`.
