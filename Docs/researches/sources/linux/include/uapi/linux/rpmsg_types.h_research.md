# Research: sources/linux/include/uapi/linux/rpmsg_types.h

## Purpose
`rpmsg_types.h` provides common rpmsg UAPI type aliases shared by rpmsg headers. It keeps endpoint address fields stable and explicit across architectures.

## Important APIs/Data Structures
The key exported type is `rpmsg_addr_t`, an unsigned 32-bit address type used for rpmsg endpoint source and destination addresses.

## Control Flow
There is no control flow. Other rpmsg UAPI structures include this type when they need to pass endpoint addresses between userspace and the kernel.

## Dependencies
The header depends on Linux fixed-width type definitions. It deliberately contains only a small common type surface.

## Integration Points
It is integrated by `rpmsg.h` and any userspace code that compiles against rpmsg endpoint definitions.

## Risks
Changing the size or signedness of `rpmsg_addr_t` would break endpoint ABI compatibility. Callers also need to distinguish valid bus-specific addresses from reserved or wildcard values defined elsewhere in rpmsg core behavior.

## Test/Build Signals
Signals include successful inclusion by rpmsg UAPI consumers and structure-size checks for headers that embed `rpmsg_addr_t`.

