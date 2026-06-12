# Research: sources/linux/drivers/s390/net/smsgiucv.h

## Purpose
This header defines the small public interface for the S/390 SMSG IUCV driver. It exposes the driver name used on the IUCV bus and callback registration functions used by SMSG consumers.

## Important APIs/Data Structures
- `SMSGIUCV_DRV_NAME` is the bus driver name string, `SMSGIUCV`.
- `smsg_register_callback()` registers a prefix-matching callback.
- `smsg_unregister_callback()` removes a previously registered prefix/callback pair.
- Callback functions receive the sender user ID and mutable message string.

## Control Flow
The header has no executable control flow. It defines the interface implemented by `smsgiucv.c` and consumed by `smsgiucv_app.c`.

## Dependencies
The header has no explicit include dependencies in this file. Its declarations assume standard C pointer types and callback signatures available to both the base driver and consumers.

## Integration Points
`SMSGIUCV_DRV_NAME` is used by the base driver when registering with the IUCV bus and by the application module when finding the driver. The callback APIs are exported by the base driver and allow modules to subscribe to selected SMSG prefixes.

## Risks
The header does not document callback context or prefix lifetime requirements; consumers must infer from the implementation that callbacks run from the message path and that prefixes are stored by pointer. Signature changes would require coordinated updates to both the base driver and all consumers.

## Test/Build Signals
Build signals include both `smsgiucv.c` and `smsgiucv_app.c` compiling against the same prototypes. Runtime signals are indirect: the app module must find the `SMSGIUCV` driver name and successfully register and unregister its callback.
