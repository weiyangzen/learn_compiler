# Research: sources/linux/include/uapi/linux/vbox_vmmdev_types.h

## Purpose
`vbox_vmmdev_types.h` defines shared VirtualBox VMMDev and HGCM type definitions used by the guest driver ioctl interface and related VirtualBox shared-folder or host-guest communication code. It focuses on request typing, requestor classification, HGCM service locations, HGCM parameter formats, and page-list payloads.

## Important APIs/Data Structures
`enum vmmdev_request_type` assigns stable numeric request IDs for mouse status, host version/time, guest info/status/capabilities, display-change requests, HGCM connect/disconnect/call/cancel, video acceleration, seamless mode, credentials, guest stats, memory ballooning, logging, CPU hotplug, shared modules, heartbeat, bugcheck, and monitor-position updates. `VMMDEVREQ_HGCM_CALL` selects the 32-bit or 64-bit request number based on `__BITS_PER_LONG`.

Requestor macros classify user identity, kernel/user mode, console association, VirtualBox group membership, trust level, and user-device origin. HGCM service location types and `struct vmmdev_hgcm_service_location` describe local host services by fixed 128-byte service name. HGCM parameters use `enum vmmdev_hgcm_function_parameter_type`, `struct vmmdev_hgcm_function_parameter32`, `struct vmmdev_hgcm_function_parameter64`, and the word-size alias `vmmdev_hgcm_function_parameter`. `struct vmmdev_hgcm_pagelist` describes locked page lists with direction flags.

## Control Flow
The header has no executable flow. Runtime flow is request-driven: a guest builds a request with a `vmmdev_request_type`, annotates requestor bits, and optionally embeds HGCM parameters or page lists. Host/VMMDev code interprets parameter type tags and copies data according to direction flags.

## Dependencies
It includes `<asm/bitsperlong.h>` for 32/64-bit ABI selection and `<linux/types.h>` for fixed-width integer types and flexible-array helpers. The local `VMMDEV_ASSERT_SIZE` macro enforces compile-time structure sizes because these layouts cross the guest-host boundary.

## Integration Points
This header feeds `vboxguest.h` ioctls, especially VMMDev request and HGCM call paths. It also provides shared definitions for guest additions components that speak HGCM services through the guest driver.

## Risks
The major risks are structure layout and word-size mismatch. The 32-bit and 64-bit HGCM parameter structures differ, and the request selector changes with `__BITS_PER_LONG`. Packed unions and compile-time size assertions are part of the ABI; removing packing or changing reserved/layout fields would break host communication.

## Test/Build Signals
Signals include building both 32-bit and 64-bit userspace consumers, confirming all `VMMDEV_ASSERT_SIZE` typedefs compile, testing HGCM connect/call flows with scalar, pointer, and page-list parameters, and verifying requestor bit masks are preserved exactly.
