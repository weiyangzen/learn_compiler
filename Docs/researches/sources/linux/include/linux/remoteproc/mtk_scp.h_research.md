# Research: sources/linux/include/linux/remoteproc/mtk_scp.h

## Purpose
This header exposes MediaTek SCP remote-processor helper APIs and inter-processor interrupt IDs. It lets MediaTek multimedia and system drivers acquire an SCP handle, register IPI handlers, send messages, query capabilities, and map SCP data memory addresses.

## Important APIs/data structures
`scp_ipi_handler_t` is the callback type. `enum scp_ipi_id` defines message channels such as `SCP_IPI_INIT`, video decode/encode channels, MDP, ISP, DIP, FD, ChromeOS host command, image-system command, and non-secure service. Public functions include `scp_get`, `scp_put`, `scp_get_device`, `scp_get_rproc`, `scp_ipi_register`, `scp_ipi_unregister`, `scp_ipi_send`, capability queries, and `scp_mapping_dm_addr`.

## Control flow
Client drivers obtain an `mtk_scp`, register a handler for an IPI ID, send buffers with optional wait semantics, and receive callbacks with payload length and private data. Cleanup unregisters handlers and drops the SCP reference.

## Dependencies
It includes `linux/platform_device.h` and forward-declares `struct mtk_scp`; it also exposes `struct rproc` through function prototypes without including `remoteproc.h`.

## Integration points
It integrates MediaTek SCP remoteproc support with codecs, image processing, camera, and command-service clients. `scp_get_rproc` bridges clients to the generic remoteproc handle.

## Risks
IPI ID collisions, invalid payload lengths, or missing unregister calls can break cross-processor communication. Callers must respect SCP firmware availability and lifetime rules around `scp_get`/`scp_put`.

## Test/build signals
Signals include builds of MediaTek SCP clients, successful SCP firmware boot, IPI registration/send/receive tests for each used ID, capability query checks, and memory mapping validation for SCP data-memory addresses.
