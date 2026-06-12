# Research: sources/linux/include/linux/ppp_channel.h

## Purpose
Defines the interface between generic PPP and lower-level PPP channels that transmit and receive PPP frames over specific media.

## Important APIs/data structures
`struct ppp_channel_ops` provides `start_xmit`, `ioctl`, and optional forwarding-path fill callbacks. `struct ppp_channel` stores private channel data, ops, MTU, required headroom, opaque PPP attachment, speed, and direct transmit flag. Public APIs include `ppp_output_wakeup()`, `ppp_input()`, `ppp_input_error()`, channel register/unregister functions, channel index/unit lookup, and `ppp_dev_name()`.

## Control flow
A channel driver initializes a `ppp_channel`, registers it with a network namespace or default PPP layer, passes received packets to `ppp_input()`, wakes output when ready, and unregisters on hangup/removal after quiescing callbacks.

## Dependencies
Depends on sk_buffs, poll definitions, lists, network namespaces, and net-device path structures.

## Integration points
Used by PPPoE, serial PPP, L2TP, and other PPP transports to connect media-specific drivers to generic PPP units and `/dev/ppp` ioctls.

## Risks
The locking note is explicit: channel code must ensure no generic PPP procedures are executing when unregistering. `ppp_dev_name()` requires RCU read lock. MTU/headroom mistakes can corrupt skbs.

## Test/build signals
Build PPP channel users. Runtime tests should cover registration, transmit backpressure, receive delivery, input error paths, device name lookup under RCU, and unregister under load.
