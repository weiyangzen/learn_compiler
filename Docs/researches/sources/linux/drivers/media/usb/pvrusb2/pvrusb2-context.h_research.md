# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-context.h

## Purpose
Defines the PVRUSB2 context/channel structures and lifecycle APIs shared by the driver's user-facing interfaces.

## Important APIs/Data Structures
- `struct pvr2_context_stream` wraps a `pvr2_stream` with the current channel user.
- `struct pvr2_context` stores channel lists, global list links, hardware state, video stream wrapper, flags, mutex, and setup callback.
- `struct pvr2_channel` stores links into a context, claimed stream, hardware pointer, input mask, and check callback.
- Declares context global init/done, context create/disconnect, channel init/done, input limit, stream claim, and MPEG stream creation APIs.

## Control Flow
This header describes the relationships used by `pvrusb2-context.c`: contexts own channels and a shared video stream, while channels can restrict inputs and claim/release stream access.

## Dependencies
Includes Linux mutex, USB, and workqueue headers. Forward declares hardware, stream, and ioread structures.

## Integration Points
Included by DVB and other interface modules that need to create channels or attach to shared hardware streams.

## Risks
The structs expose internal list links and flags to all includers, so callers can become tightly coupled to context internals. Misuse of channel fields outside the context APIs can violate ownership.

## Test/Build Signals
Builds validate that all interface modules agree on context/channel layout and function prototypes.
