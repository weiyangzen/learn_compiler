# Research: sources/linux/net/x25/x25_route.c

## Purpose

`x25_route.c` maintains the X.25 route table, validates X.25-capable devices, performs longest-prefix route lookup, and implements route ioctls.

## Important APIs/Data Structures

- `x25_route_list` and `x25_route_list_lock` hold route entries.
- `x25_add_route()` and `x25_del_route()` mutate the list.
- `x25_route_device_down()` removes routes for a device.
- `x25_dev_get()` validates an up `ARPHRD_X25` device.
- `x25_get_route()` returns a referenced best route.
- `x25_route_ioctl()` handles `SIOCADDRT` and `SIOCDELRT`.

## Control Flow

Route add checks for duplicates with matching prefix and significant digits, allocates a route, initializes its address prefix padded with zeros, stores the device pointer, and inserts it. Delete removes an exact address/digit/device match. Lookup scans all routes and picks the matching route with the most significant digits. Device-down cleanup removes all routes using the device. Ioctl handling copies a route request from user space, validates digit count, resolves the device, and dispatches add or delete.

## Dependencies

The file depends on netdevice lookup in `init_net`, ARPHRD_X25 device type, list/refcount helpers from `net/x25.h`, uaccess helpers, and caller-side capability checks from `af_x25.c`.

## Integration Points

`af_x25.c` uses `x25_get_route()` during connect and route ioctls from `x25_ioctl()`. `x25_forward.c` uses route lookup for forwarded calls. Netdevice notifications call `x25_route_device_down()`.

## Risks

Routes store raw device pointers and rely on device-down cleanup and references during ioctl resolution. Prefix matching uses `memcmp()` over `sigdigits`, so route address normalization matters. The route table is global to `init_net`.

## Test/Build Signals

Tests should cover adding/deleting routes, duplicate rejection, longest-prefix lookup, invalid digit counts over 15, rejection of down or non-X.25 devices, and route removal on device down.
