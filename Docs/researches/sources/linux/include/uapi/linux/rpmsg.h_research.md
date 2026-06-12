# Research: sources/linux/include/uapi/linux/rpmsg.h

## Purpose
`rpmsg.h` exposes the userspace control ABI for the remote processor messaging bus. It lets userspace create and destroy rpmsg endpoints associated with remote services.

## Important APIs/Data Structures
`struct rpmsg_endpoint_info` carries endpoint name, source address, and destination address. Ioctl definitions include `RPMSG_CREATE_EPT_IOCTL` and `RPMSG_DESTROY_EPT_IOCTL`. The header also defines maximum endpoint-name sizing through `RPMSG_NAME_SIZE`.

## Control Flow
Userspace opens an rpmsg control device, fills `rpmsg_endpoint_info`, and issues the create ioctl. The kernel validates the requested local and remote addresses, binds an endpoint to the rpmsg device, and exposes endpoint communication through rpmsg character devices. Destroy requests tear down the endpoint and release addressing resources.

## Dependencies
The header depends on Linux fixed-width types and ioctl definitions. It is tied to the rpmsg core, rpmsg character driver, and platform remoteproc transports.

## Integration Points
Integration points include `/dev/rpmsg_ctrl*`, rpmsg char devices, remote firmware service announcements, and userspace daemons that communicate with remote processors on SoCs.

## Risks
Endpoint address collisions, stale endpoints after remote processor restart, and name truncation are important ABI risks. Since the remote peer is often firmware, user/kernel validation must treat endpoint addresses and payload routing as trust-boundary inputs.

## Test/Build Signals
Signals include UAPI compile tests, ioctl create/destroy tests against a virtual or hardware rpmsg transport, endpoint name length boundary tests, and restart tests that verify endpoints are cleaned up when the remote processor resets.

