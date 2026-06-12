# Research: sources/linux/drivers/net/wwan/rpmsg_wwan_ctrl.c

## Purpose
Implements a generic WWAN control-port bridge over RPMSG channels. It exposes selected remote-processor channels as WWAN ports and forwards data between RPMSG endpoints and WWAN core SKBs.

## Important APIs/Data Structures
Module entry is `module_rpmsg_driver(rpmsg_wwan_ctrl_driver)`. `struct rpmsg_wwan_dev` stores the RPMSG device, WWAN port, and per-open endpoint. WWAN port ops include start, stop, nonblocking TX, blocking TX, and TX poll. RPMSG device IDs map `DATA5_CNTL` to QMI and `DATA4`/`DATA1` to AT ports.

## Control Flow
Probe finds the first platform-device ancestor to use as the WWAN parent, allocates state, and creates a WWAN port using the RPMSG ID's driver data as port type. Starting the port creates an RPMSG endpoint with the channel name and source address. Incoming RPMSG callbacks allocate an SKB, copy the payload, and deliver it through `wwan_port_rx`. TX uses `rpmsg_trysend` for nonblocking writes or `rpmsg_send` for blocking writes, consuming the SKB on success. Stop destroys the endpoint.

## Dependencies
Depends on RPMSG core, platform-device hierarchy, WWAN port APIs, SKBs, module device tables, and RPMSG endpoint polling.

## Integration Points
Used on Qualcomm SoCs with integrated modems where modem control channels are exposed via RPMSG. The WWAN parent selection groups the ports under the modem remoteproc platform device.

## Risks
`rpmsg_wwan_find_parent` assumes the first platform ancestor is the right WWAN parent; new platforms may need different parent selection. TX functions assume `ept` exists after port start. RX allocation uses `GFP_ATOMIC` and can drop packets under pressure. Nonblocking TX returns RPMSG errors without consuming the SKB, preserving WWAN core ownership expectations.

## Test/Build Signals
Requires RPMSG and WWAN core. Tests should bind all ID-table names, start/stop endpoints repeatedly, verify QMI/AT port types, exercise blocking and nonblocking TX, poll readiness, and inject RX payloads with allocation failure handling.
