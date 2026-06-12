# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/usb.c

## Purpose
This file implements MT7601U USB device binding, endpoint discovery, coherent URB buffer helpers, vendor control requests, register read/write primitives, probe/remove, and suspend/resume handling.

## Important APIs/data structures
- `mt7601u_device_table` lists supported USB vendor/product IDs.
- Buffer helpers are `mt7601u_usb_alloc_buf()`, `mt7601u_usb_free_buf()`, `mt7601u_usb_submit_buf()`, and `mt7601u_complete_urb()`.
- Vendor/register helpers include `mt7601u_vendor_request()`, `mt7601u_vendor_reset()`, `mt7601u_rr()`, `mt7601u_wr()`, `mt7601u_rmw()`, `mt7601u_rmc()`, `mt7601u_wr_copy()`, and `mt7601u_addr_wr()`.
- USB driver callbacks include probe, disconnect, suspend, and resume.

## Control flow
Probe allocates the device, resets and refs the USB device, stores interface data, allocates a vendor request buffer, discovers bulk endpoints, waits for ASIC readiness, validates ASIC revision, warns if eFUSE is absent, initializes hardware, registers the mac80211 device, and marks the device initialized. Disconnect unregisters mac80211, runs cleanup, clears interface data, drops the USB ref, destroys the stats workqueue, and frees the hardware object.

Vendor control requests retry up to ten times unless the device is gone. Register reads and writes serialize on `vendor_req_mutex`; 32-bit writes are split into two 16-bit vendor writes. Submit helpers choose bulk IN/OUT pipes from endpoint arrays and use pre-mapped coherent DMA.

## Dependencies
The file depends on Linux USB/module APIs, local `mt7601u.h`, `usb.h`, register definitions, and tracepoints. Hardware init/register device/cleanup functions are declared in `mt7601u.h` but implemented outside this file.

## Integration points
MCU, PHY, MAC, and DMA code all depend on the register access primitives. Firmware upload uses USB buffer submission and vendor FCE writes. Module loading is driven by `module_usb_driver()`, making this file the bus entry point for the MT7601U subdriver.

## Risks
Register accesses above 16-bit offsets warn because vendor requests carry 16-bit offsets. Endpoint ordering must match enum indices expected by DMA and MCU code. Error cleanup in probe must release USB refs and workqueues exactly once. Vendor request retries can mask intermittent transport errors but still set the removed bit on `-ENODEV`.

## Test/build signals
Build validates USB ID table and module metadata. Runtime signals include successful probe logs with ASIC/MAC revisions, firmware module declaration for `mt7601u.bin`, correct endpoint count, clean disconnect, and working suspend/resume hardware reinitialization.
