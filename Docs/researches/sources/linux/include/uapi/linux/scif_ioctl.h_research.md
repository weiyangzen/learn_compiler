# Research: sources/linux/include/uapi/linux/scif_ioctl.h

## Purpose
`scif_ioctl.h` defines the ioctl ABI for Intel SCIF, the Symmetric Communications Interface used for host-coprocessor communication on MIC-style systems. It exposes endpoint connection, messaging, memory registration, remote copy, node discovery, and fence operations.

## Important APIs/Data Structures
Key structures include `scif_port_id`, `scifioctl_connect`, `scifioctl_accept`, `scifioctl_msg`, `scifioctl_reg`, `scifioctl_unreg`, `scifioctl_copy`, `scifioctl_fence_mark`, `scifioctl_fence_signal`, and `scifioctl_node_ids`. Ioctls include `SCIF_BIND`, `SCIF_LISTEN`, `SCIF_CONNECT`, accept request/registration calls, send/recv, register/unregister memory, read/write and vector read/write remote copies, node ID queries, and fence mark/wait/signal.

## Control Flow
Userspace creates an endpoint, binds and listens or connects to a remote node/port, accepts connections, sends messages, registers memory windows, performs remote memory copy operations, and uses fences to order completion. The kernel validates endpoints, copies user buffers, pins or maps memory, and coordinates transport operations with the SCIF fabric.

## Dependencies
The header depends on Linux fixed-width types and ioctl encoding. It assumes userspace pointers and offsets are represented with explicit 64-bit fields for compatibility.

## Integration Points
Integration points include SCIF character devices, MIC runtime libraries, host/coprocessor applications, and low-level remote memory access tests.

## Risks
This ABI handles user pointers, remote offsets, lengths, and memory registration, so bounds checking and 32/64-bit compatibility are critical. Fence ordering mistakes can expose stale data or prematurely reuse memory. Endpoint lifecycle races can affect blocking send/receive and accept flows.

## Test/Build Signals
Signals include UAPI compilation, ioctl-number stability, endpoint connect/accept tests, send/recv round trips, memory registration and remote copy tests, fence ordering tests, and compat userspace checks.

