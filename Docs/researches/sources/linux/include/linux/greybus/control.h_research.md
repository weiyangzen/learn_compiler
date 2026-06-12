# Research: sources/linux/include/linux/greybus/control.h

## Purpose
This header declares the Greybus control protocol object and operations used to manage an interface after the control connection is established.

## Important APIs/Data Structures
`struct gb_control` embeds a device, points to the interface and control connection, stores negotiated protocol version, capability flags for bundle activate/version support, and vendor/product strings. APIs create, add, enable, disable, suspend, resume, reference, and release control objects and issue control protocol operations.

## Control Flow
An interface creates a control object, enables the control connection, negotiates or queries versions, obtains manifest size/data, and sends connected/disconnected/mode-switch and power-management operations as interface and bundle state changes.

## Dependencies
The header depends on device model types, Greybus interface and connection types, and packed control message layouts from `greybus_protocols.h`.

## Integration Points
Interface activation uses control operations to retrieve manifests and notify CPort state. Bundle runtime PM uses bundle suspend/resume/deactivate/activate helpers. Mode-switch preparation/completion coordinates with connection and interface state.

## Risks
Capability booleans must reflect remote protocol support before newer bundle operations are used. Control operations can fail during disconnect or mode switch, so callers need robust cleanup paths.

## Test/Build Signals
Build signals include Greybus control implementation. Runtime signals include manifest retrieval, protocol version negotiation, connected/disconnected notifications, bundle PM operation return codes, and mode-switch sequencing.
