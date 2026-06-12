# Research: sources/linux/include/uapi/linux/virtio_rtc.h

## Purpose
Defines the virtio RTC/time device ABI for reading clocks, cross-timestamps, clock capabilities, alarm state, and alarm notifications.

## Important APIs/data structures
Exports feature `VIRTIO_RTC_F_ALARM`, request IDs for reads, config/capability queries, alarm operations, status codes, notification IDs, request/response headers, read/cross-read structs, clock capability structs, alarm structs, and request/response unions.

## Control flow
A driver sends typed requests with a request header, receives typed responses with status, may query supported clocks and counters, performs read or cross-timestamp reads, configures alarms when negotiated, and consumes alarm notifications.

## Dependencies
It includes `linux/types.h`; fields use little-endian fixed-width types.

## Integration points
Integrates with guest timekeeping, RTC/alarm frameworks, virtual platform clocks, and VMM time synchronization devices.

## Risks
Time ABI risks include counter/time pairing errors, leap-smear semantic mismatch, invalid clock IDs, and alarm enable state races.

## Test/build signals
Runtime checks should cover UTC/TAI/monotonic reads, cross-timestamp monotonicity, capability discovery, alarm set/read/enable, and notification delivery.
