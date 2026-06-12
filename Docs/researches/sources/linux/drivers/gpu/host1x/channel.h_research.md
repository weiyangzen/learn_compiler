# Research: sources/linux/drivers/gpu/host1x/channel.h

## Purpose
Declares host1x channel-list and channel objects used by clients, CDMA, and hardware submission code.

## Important APIs/data structures
`struct host1x_channel_list` holds the channel array, allocation bitmap, and lock. `struct host1x_channel` carries ID, device/client pointers, a submit mutex, embedded CDMA state, MMIO base, and kref. Public functions allocate, look up, stop, and free channels.

## Control flow
A channel is acquired from the list bitmap, initialized by hardware ops, used for submissions through its submit lock and CDMA, then released by kref callback.

## Dependencies
Includes `cdma.h` and uses host1x client/device abstractions declared elsewhere.

## Integration points
Embedded in `struct host1x` and consumed by `channel.c`, hardware channel ops, debug dumps, and runtime PM stop paths.

## Risks
Because CDMA is embedded, channel lifetime controls push-buffer lifetime. Holding stale channel pointers after `host1x_channel_put()` can access freed or recycled hardware state.

## Test/build signals
Compile checks come from generic and hardware channel code. Runtime validation is the absence of channel allocation leaks and successful debug enumeration by index.
