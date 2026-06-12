# Research: sources/linux/include/uapi/linux/dvb/ca.h

## Purpose
This header defines the DVB Conditional Access userspace API for common interface slots, smart cards, built-in descramblers, messages, and control words.

## Important APIs/data structures
`struct ca_slot_info` identifies a CA slot number, type, and module presence or readiness flags. `struct ca_descr_info` reports descrambler count and supported descrambling systems. `struct ca_caps` summarizes slot and descrambler capabilities. `struct ca_msg` transfers up to 256 bytes to or from a CI CAM. `struct ca_descr` sets an 8-byte even or odd control word for a descrambler slot.

Ioctls include `CA_RESET`, capability and slot queries, descrambler info, message receive/send, and `CA_SET_DESCR`.

## Control flow
Userspace queries CA capabilities, probes each slot, waits until a module is present and ready, exchanges CAM messages, and programs descrambler control words by index and parity. Reset can reinitialize the CA device or module path.

## Dependencies
This header relies on ioctl macros from the including environment. It has no explicit type include, using C integer and byte types directly.

## Integration points
The ABI integrates with DVB adapter CA devices such as `/dev/dvb/adapter*/ca*`, demux descrambling paths, CAM middleware, and legacy applications using typedef aliases enabled outside `__KERNEL__`.

## Risks
CA message length must be bounded by the fixed 256-byte buffer. Several fields are documented as unused, so applications should not infer semantics from them. Control words are security-sensitive data and should be handled carefully in caller memory.

## Test/build signals
Build tests should verify both struct names and legacy `_t` typedefs in userspace. Runtime tests can query `CA_GET_CAP`, enumerate slots with `CA_GET_SLOT_INFO`, and validate rejection of oversized messages or invalid descrambler indices.
