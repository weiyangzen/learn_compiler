# Research: sources/linux/include/linux/rpmsg/ns.h

## Purpose
This header defines the rpmsg dynamic name service message format and registration hook. It is used to announce creation and destruction of remote rpmsg services.

## Important APIs/Data Structures
`struct rpmsg_ns_msg` contains a service name, address, and flags as packed wire data. `enum rpmsg_ns_flags` defines `RPMSG_NS_CREATE` and `RPMSG_NS_DESTROY`. `RPMSG_NS_ADDR` reserves address 53 for service advertisements. `rpmsg_ns_register_device()` registers the name-service endpoint/device support for an rpmsg device.

## Control Flow
Remote processors send name-service messages to the reserved address. The rpmsg name-service handler decodes the message, creates or removes a matching rpmsg channel, and normal driver probe/remove flow follows from bus matching.

## Dependencies
The header depends on rpmsg core definitions, rpmsg byte-order helpers, `linux/mod_devicetable.h`, and basic kernel types. The address and flag fields use rpmsg wire-endian types.

## Integration Points
Transports that support dynamic service discovery include this header to expose name-service endpoints. Client drivers indirectly depend on it when remote-created services appear as rpmsg devices.

## Risks
The packed wire layout and endianness must be preserved exactly. Service names are bounded by `RPMSG_NAME_SIZE`; malformed or unterminated names need robust handling in implementation code.

## Test/Build Signals
Exercise create and destroy announcements, endian conversion of `addr` and `flags`, service-name length boundaries, and registration on transports with and without name-service support.
