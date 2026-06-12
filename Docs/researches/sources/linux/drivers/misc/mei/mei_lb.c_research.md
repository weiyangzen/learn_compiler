# Research: sources/linux/drivers/misc/mei/mei_lb.c

## Purpose
`mei_lb.c` implements the MEI Late Binding firmware update/upload client driver. It exposes a component operation to Intel graphics drivers so runtime configuration payloads can be sent through MEI to authentication firmware. It supports the legacy MKHI-based late-binding protocol and a newer chunked late-binding protocol.

## Important APIs/data structures
The main exported-to-component surface is `struct intel_lb_component_ops mei_lb_ops`, with `.push_payload = mei_lb_push_payload`. Protocol data structures include `struct mei_lb_req` and `struct mei_lb_rsp` for version 1, based on `struct mkhi_msg_hdr`, and `struct mei_lb2_header`, `struct mei_lb2_req`, `struct mei_lb2_rsp_header`, and `struct mei_lb2_rsp` for version 2. Device matching uses two MEI UUIDs: `MEI_GUID_MKHI` for v1 and `MEI_GUID_LB` for v2.

## Control flow
`mei_lb_probe()` registers a component master with a typed match callback. When graphics binds, `mei_lb_component_master_bind()` publishes `mei_lb_ops`. A graphics caller invokes `mei_lb_push_payload()`, which enables the MEI client, selects v2 when the client UUID matches `MEI_GUID_LB`, otherwise uses MKHI v1, then disables the client. V1 allocates one request sized with `struct_size()`, sends it, receives a response, and validates MKHI group/command/result. V2 allocates an MTU-sized request, loops over payload chunks, marks first/last chunk flags, and expects a valid response after each chunk.

## Dependencies
The driver depends on the MEI client bus, Linux component framework, PCI helpers, UUID helpers, and Intel DRM component headers: `i915_component.h` and `intel_lb_mei_interface.h`. It includes local `mkhi.h` for MKHI graphics group identifiers.

## Integration points
The component match function connects the MEI client to Intel PCI graphics requesters. It handles both standalone PCI MEI devices and auxiliary MEI devices by comparing parent or grandparent devices. The MEI client transport is via `mei_cldev_enable()`, `mei_cldev_send_timeout()`, `mei_cldev_recv_timeout()`, `mei_cldev_mtu()`, and `mei_cldev_uuid()`.

## Risks
Payload sizing is protocol-sensitive. V1 rejects requests larger than MTU, while V2 calculates chunks from `mei_cldev_mtu() - sizeof(*req)` and assumes a positive data capacity. Bad firmware responses are mapped to protocol errors or returned firmware status. The component parent matching is topology-dependent and can fail if device hierarchy assumptions change.

## Test/build signals
Build requires the MEI client bus and Intel DRM component interfaces. Runtime signals include successful `mei_lb` MEI client probing, component binding to the graphics driver, successful payload upload, and expected error logs for malformed or firmware-rejected responses.
