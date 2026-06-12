# Research: sources/linux/drivers/gnss/usb.c

## Purpose
- Implements a generic USB GNSS receiver transport.
- Exposes USB bulk endpoint data through the GNSS core character device and supports synchronous raw writes over bulk out.

## Important APIs/Data Structures
- `struct gnss_usb` stores `usb_device`, `usb_interface`, `gnss_device`, read URB, and write pipe.
- `gnss_usb_gnss_ops` implements GNSS open, close, and write_raw.
- `gnss_usb_rx_complete()` handles bulk-in completions, pushes received bytes to the GNSS FIFO, and resubmits the URB.
- USB id table currently matches Sierra Wireless XM1210 `1199:b000`.

## Control Flow
- Probe finds common bulk in/out endpoints, allocates transport and GNSS core state, allocates a read URB and buffer, fills the bulk URB, registers the GNSS device, and stores interface data.
- Open submits the read URB; close kills it.
- Completion ignores normal stop statuses, reports pipe errors, inserts non-empty payloads into the GNSS FIFO, and resubmits for continuous reading.
- Writes duplicate the user buffer into kernel memory and send it with `usb_bulk_msg()` using a one-second timeout.
- Disconnect deregisters the GNSS device, frees URB/buffer, drops the GNSS reference, and frees transport state.

## Dependencies
- Depends on USB core, endpoint discovery helpers, URB APIs, and GNSS core.
- Uses the GNSS type `GNSS_TYPE_NMEA`.

## Integration Points
- Bridges USB bulk devices to the same `/dev/gnssN` ABI as serial GNSS receivers.
- Module USB id table controls automatic binding for supported receivers.

## Risks
- Only devices in the static id table bind; generic class matching is not attempted.
- URB resubmit failures other than disconnect/permission are logged but leave reception stopped.
- `usb_bulk_msg()` writes are synchronous and allocate a temporary copy per call.

## Test/Build Signals
- Build success checks USB and GNSS API integration.
- Runtime signals include device binding by id, `/dev/gnssN` type NMEA, continuous bulk-in data after open, dropped-byte debug logs when the FIFO fills, and clean URB teardown on disconnect.
