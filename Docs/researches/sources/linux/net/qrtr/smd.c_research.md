# Research: sources/linux/net/qrtr/smd.c

## Purpose
Implements the RPMSG/SMD transport adapter for QRTR. It forwards RPMSG `IPCRTR` channel payloads into the QRTR core and sends QRTR skbs back over RPMSG.

## Important APIs/Data Structures
- `struct qrtr_smd_dev` wraps a QRTR endpoint, RPMSG endpoint channel, and device pointer.
- `qcom_smd_qrtr_callback()` handles incoming RPMSG data and calls `qrtr_endpoint_post()`.
- `qcom_smd_qrtr_send()` is the QRTR endpoint transmit callback and uses `rpmsg_send()`.
- `qcom_smd_qrtr_probe()` and `qcom_smd_qrtr_remove()` manage endpoint registration around RPMSG device lifetime.

## Control Flow
Probe allocates wrapper state, records the RPMSG endpoint, installs `ep.xmit`, registers the QRTR endpoint with automatic node id assignment, and then stores driver data. Incoming RPMSG callbacks retrieve the wrapper and post raw packet bytes into QRTR; invalid packets are logged and converted to success so the RPMSG layer drops them. Outgoing QRTR packets are linearized, sent over RPMSG, and then either freed on error or consumed on success. Remove unregisters the QRTR endpoint and clears driver data.

## Dependencies
Depends on RPMSG driver APIs, QRTR endpoint API, skbuff linearization/free helpers, and module RPMSG registration.

## Integration Points
Selected by `CONFIG_QRTR_SMD` and built as `qrtr-smd.o`. Binds to RPMSG service name `"IPCRTR"` and declares `MODULE_ALIAS("rpmsg:IPCRTR")`.

## Risks
The probe stores driver data after endpoint registration, so a very early callback before `dev_set_drvdata()` would see no wrapper and return `-EAGAIN`. Outgoing skbs must always be consumed or freed after `rpmsg_send()`. Invalid QRTR packet handling intentionally hides the error from RPMSG to drop bad data.

## Test/Build Signals
Build requires RPMSG or the compile-test path from Kconfig. Runtime signals include RPMSG match/probe, QRTR endpoint registration, valid inbound packet delivery, invalid packet logging/drop, outbound linearization and RPMSG send, and unregister on RPMSG removal.
