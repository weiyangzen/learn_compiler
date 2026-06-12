# Research: sources/linux/drivers/xen/pvcalls-front.h

## Purpose
This header declares the socket-operation entry points exported by the Xen PV Calls frontend implementation.

## Important APIs and Data Structures
The header declares frontend helpers for socket creation, connect, bind, listen, accept, sendmsg, recvmsg, poll, and release. It includes `<linux/net.h>` for `struct socket`, `struct msghdr`, `struct sockaddr`, `poll_table`, and related network types.

## Control Flow
There is no executable control flow. The declarations define the call surface that other PV Calls socket glue code uses to forward socket operations into `pvcalls-front.c`.

## Dependencies
It depends on Linux networking types and on `pvcalls-front.c` exporting matching GPL symbols for each function.

## Integration Points
The header is the compile-time contract between the PV Calls socket layer and the frontend Xenbus driver. The function signatures mirror common `struct proto_ops` operations, allowing callers to route Linux socket operations to the Xen backend.

## Risks
Signature drift between this header, `pvcalls-front.c`, and callers will break builds. The header exposes no state validation; all connection availability, socket type checks, and backend state checks must remain in the implementation.

## Test and Build Signals
Build signals are successful compilation of callers using these prototypes and link-time resolution of the exported symbols. Runtime testing belongs to the frontend operations declared here.
