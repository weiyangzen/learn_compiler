# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/device.c

## Purpose
`device.c` implements R535 RM device, subdevice, and event object creation/destruction.

## Important APIs/Data Structures
It defines event helpers `r535_gsp_device_event_ctor`, `r535_gsp_device_event_get`, and `r535_gsp_event_dtor`, plus `r535_gsp_device_ctor`, `r535_gsp_subdevice_ctor`, and `r535_gsp_device_dtor`. `r535_device` exports the versioned device API.

## Control Flow
Device construction allocates an RM device object under a client, then allocates a subdevice. Event construction allocates a kernel callback object, links it into the client event list under the client mutex, and enables repeated notification with an RM control command. Destruction unlinks events and frees RM objects.

## Dependencies
It depends on `<rm/rm.h>`, generated R535 device/event headers, common allocation/control helpers, and GSP client event lists.

## Integration Points
It provides the internal device/subdevice hierarchy used by control commands throughout R535 RM support and by event users such as display interrupts.

## Risks
Event list updates share the client ID mutex; missing synchronization can race callbacks and teardown. Device/subdevice allocation failure prevents most RM services.

## Test/Build Signals
Runtime signal is successful device/subdevice object creation, event registration, repeated notification enablement, and clean teardown.
