# Research: sources/linux/drivers/s390/net/smsgiucv.c

## Purpose
This file implements the base S/390 IUCV special message driver. It connects to z/VM `*MSG`, enables CP SMSG delivery over IUCV, dispatches received messages to registered prefix callbacks, and exports callback registration APIs for companion modules.

## Important APIs/Data Structures
- `struct smsg_callback` stores a list node, prefix string, prefix length, and callback function.
- `smsg_register_callback()` and `smsg_unregister_callback()` are exported symbols for consumers.
- `smsg_handler` is the IUCV handler with `path_pending` and `message_pending` callbacks.
- `smsg_path` stores the active IUCV path to `*MSG`.
- `smsg_list` and `smsg_list_lock` protect registered prefix callbacks.

## Control Flow
Module init checks `machine_is_vm()`, registers an IUCV bus driver, registers the IUCV handler, allocates and connects an IUCV path to `*MSG`, then runs the CP command `SET SMSG IUCV`. Incoming paths are accepted only from `*MSG`. Incoming messages are received into a DMA-capable atomic buffer, converted from EBCDIC to ASCII, split into an eight-character sender and message body, and dispatched to the first registered callback whose prefix matches the message body. Module exit disables SMSG delivery, unregisters the IUCV handler, and unregisters the device driver.

## Dependencies
The file depends on Linux module, device, slab, export, and init APIs; S/390 IUCV APIs; z/VM CP command support; EBCDIC conversion helpers; and `smsgiucv.h` for the driver name and exported callback prototypes.

## Integration Points
Consumers register callbacks by prefix through the exported APIs; `smsgiucv_app.c` is one such consumer for the `APP` prefix. The module registers a driver named `SMSGIUCV` on the `iucv_bus`, allowing companion devices to find it. It integrates with z/VM CP SMSG routing through the `SET SMSG IUCV` and `SET SMSG OFF` commands.

## Risks
Callback invocation happens while `smsg_list_lock` is held, so callbacks must avoid sleeping or re-entering registration paths. Only the first matching prefix callback is invoked. Message receive uses `GFP_ATOMIC | GFP_DMA`, so allocation failure rejects the message. Prefix pointers are stored without copying, so callback owners must keep prefix strings alive until unregistration. The driver is meaningful only under z/VM.

## Test/Build Signals
Build signals include successful export of `smsg_register_callback()` and `smsg_unregister_callback()` and IUCV API availability. Runtime signals include module init returning protocol-not-supported outside z/VM, successful connection to `*MSG` under z/VM, callback delivery for matching prefixes, no callback for nonmatching prefixes, and cleanup disabling SMSG on module unload.
