# Research: sources/linux/include/uapi/linux/rio_cm_cdev.h

## Purpose
Defines the RapidIO channelized messaging character-device ioctl ABI.

## Important APIs/Data Structures
Key structures include `rio_cm_channel`, `rio_cm_msg`, and `rio_cm_accept`; ioctls cover endpoint list sizing/list retrieval, channel create/close/bind/listen/accept/connect, send/receive, and mport list retrieval.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 11 ioctl-style command encodings. Representative structs: `rio_cm_channel`, `rio_cm_msg`, `rio_cm_accept`. Representative enums: none found in this header. Representative macros: `_RIO_CM_CDEV_H_`, `RIO_CM_IOC_MAGIC`, `RIO_CM_EP_GET_LIST_SIZE`, `RIO_CM_EP_GET_LIST`, `RIO_CM_CHAN_CREATE`, `RIO_CM_CHAN_CLOSE`, `RIO_CM_CHAN_BIND`, `RIO_CM_CHAN_LISTEN`, `RIO_CM_CHAN_ACCEPT`, `RIO_CM_CHAN_CONNECT`, `RIO_CM_CHAN_SEND`, `RIO_CM_CHAN_RECEIVE`, `RIO_CM_MPORT_GET_LIST`.

## Control Flow
Userspace discovers RapidIO endpoints, creates and binds channels, listens or connects, accepts inbound channels, and transfers messages through ioctl-managed buffers.

## Dependencies
Includes `linux/types.h`; ioctl encoding macros are expected from standard UAPI inclusion context. Direct includes: `linux/types.h`. Include guard: `_RIO_CM_CDEV_H_`. Representative ioctl commands: `RIO_CM_EP_GET_LIST_SIZE`, `RIO_CM_EP_GET_LIST`, `RIO_CM_CHAN_CREATE`, `RIO_CM_CHAN_CLOSE`, `RIO_CM_CHAN_BIND`, `RIO_CM_CHAN_LISTEN`, `RIO_CM_CHAN_ACCEPT`, `RIO_CM_CHAN_CONNECT`, `RIO_CM_CHAN_SEND`, `RIO_CM_CHAN_RECEIVE`, `RIO_CM_MPORT_GET_LIST`.

## Integration Points
Used by RapidIO messaging applications, the rio_cm cdev driver, endpoint discovery, and multiport RapidIO deployments.

## Risks
Message buffer pointers/sizes and channel IDs require strict validation. Endpoint-list ioctls are in/out operations and can race topology changes.

## Test/Build Signals
Signals include rio_cm driver build coverage, ioctl compile tests, endpoint-list sizing tests, channel lifecycle tests, send/receive loopback, and invalid buffer validation.
