# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-port.h

## Purpose
This header defines MMAL port types, port capability flags, and the firmware-facing `struct mmal_port` layout used by VideoCore MMAL components.

## Important APIs/Data Structures
- `enum mmal_port_type` identifies unknown, control, input, output, and clock ports.
- `MMAL_PORT_CAPABILITY_PASSTHROUGH`, `MMAL_PORT_CAPABILITY_ALLOCATION`, and `MMAL_PORT_CAPABILITY_SUPPORTS_EVENT_FORMAT_CHANGE` describe port capabilities.
- `struct mmal_port` carries port identity, enable state, format pointer, buffer requirements, selected buffer counts/sizes, parent component, userdata, and capabilities.

## Control Flow
The header has no runtime control flow. MMAL implementation code reads port metadata from firmware, updates writable buffer fields, and sends port configuration changes back over VCHIQ.

## Dependencies
The header relies on fixed-width kernel integer types being available from including code. It is part of the MMAL message structure family and is normally used with `mmal-msg-format.h`.

## Integration Points
MMAL component and port management code uses this layout to enumerate ports, decide buffer allocation strategy, configure buffer counts and sizes, and determine whether format-change events are supported.

## Risks
Most fields are read-only by contract; writing firmware-owned metadata could produce invalid component state. Buffer count, size, and alignment fields directly affect DMA/buffer queue behavior. The comment notes that pointer-like values are generally represented by additional message structures, so callers must not treat remote fields as host pointers.

## Test/Build Signals
Build signals are successful inclusion by MMAL VCHIQ code. Runtime signals include accurate port enumeration, sane recommended/minimum buffer values, successful port enable/disable flows, and correct response to format-change capability flags.
