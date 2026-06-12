# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp-hid.c

## Purpose
This file is the HID low-level glue for ISHTP-backed HID devices. It exposes firmware-enumerated ISH HID devices to the Linux HID core and translates HID core report callbacks into ISHTP HID client requests.

## Important APIs/Data Structures
- `ishtp_hid_ll_driver` provides HID callbacks for parse/start/stop/open/close/request/wait/raw_request.
- `struct ishtp_hid_data` is allocated per HID device and stores device index, client link, request completion state, wait queue, and raw request buffer state.
- `ishtp_hid_probe()` allocates and registers one `hid_device` for a firmware-enumerated HID sensor hub.
- `ishtp_hid_remove()` destroys all HID devices registered for a client.
- `ishtp_hid_wakeup()` completes waiters for GET/SET report responses.

## Control Flow
During HID registration, `ishtp_hid_parse()` parses the report descriptor previously fetched by `ishtp-hid-client.c`. HID core GET/SET callbacks set `request_done` false, build or point to report buffers, call `hid_ishtp_get_report()` or `hid_ishtp_set_feature()`, and wait through `hid_hw_wait()` / `.wait`. The wait callback first ensures the ISHTP link is ready, then waits up to three seconds for `ishtp_hid_wakeup()`.

`ishtp_hid_probe()` creates a HID device, allocates per-HID data, links it to client state, sets bus type `BUS_INTEL_ISHTP`, assigns vendor/product IDs from firmware-provided `device_info`, names the device, and calls `hid_add_device()`. Removal iterates registered devices, destroys them, frees their private data, and clears pointers.

## Dependencies
- Linux HID core and input UAPI definitions.
- ISHTP client interface helpers exposed through `ishtp-hid.h`.
- Firmware descriptors and device information populated by `ishtp-hid-client.c`.

## Integration Points
- Called by the ISHTP HID client after enumeration and descriptor retrieval.
- HID core calls this LL driver for report parsing, feature requests, raw requests, and waits.
- Report response completion is driven by `process_recv()` in `ishtp-hid-client.c`.
- Parent device is the ISHTP client device returned by `ishtp_device()`.

## Risks
- Raw and normal requests share `request_done` state; overlapping HID requests could confuse response matching.
- SET_REPORT allocates buffers with extra alignment slack for unaligned 64-bit accesses expected in lower layers.
- The wait path times out after three seconds and resets `request_done`, so delayed firmware responses may be dropped or misattributed.
- `le16_to_cpu()` is used on constant/vendor fields and firmware-provided IDs, so descriptor endianness assumptions matter.

## Test/Build Signals
- Builds as part of `intel-ishtp-hid.o`.
- HID registration failures are returned from `hid_add_device()`.
- Runtime diagnostics include HID response timeout messages and traces around HID allocation and waits.
