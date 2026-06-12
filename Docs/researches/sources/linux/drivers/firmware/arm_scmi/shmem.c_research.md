# Research: sources/linux/drivers/firmware/arm_scmi/shmem.c

## Purpose
`shmem.c` implements shared-memory transport helpers for SCMI transports that use the SCMI Shared Memory Transport layout. It prepares TX messages, fetches responses/notifications, clears channels, polls completion, and maps DT-described shmem regions.

## Important APIs/Data Structures
`struct scmi_shared_mem` models the SCMI shmem layout: status, flags, length, message header, and payload.

`struct scmi_shmem_io_ops` instances select either default byte-copy IO or 32-bit aligned IO for shmem regions that declare `reg-io-width = <4>`.

`scmi_shmem_ops` exports the shared-memory operations table returned by `scmi_shared_mem_operations_get()`.

## Control Flow
`shmem_tx_prepare()` waits for the channel-free bit up to twice the configured RX timeout, marks the channel busy, writes interrupt flags, length, packed header, and payload.

Fetch helpers read the response or notification length, copy status and payload into the xfer RX buffer, and clamp to caller capacity.

Completion helpers inspect channel status and token. Setup parses the `shmem` phandle, validates compatible string and size, maps the resource, and chooses IO ops.

## Dependencies
The file depends on kernel IO accessors, OF address parsing, resources, timing helpers, processor spin wait, and SCMI common structures from `common.h`.

## Integration Points
Mailbox, SMC, and OP-TEE static-shmem transports call these helpers through `core->shmem`. The helper hides layout details from transports while leaving signaling to the transport-specific doorbell/IRQ path.

## Risks
A stuck firmware-owned channel can cause warnings and likely permanent transport compromise. Incorrect DT shmem size or compatible rejects setup. The 32-bit copy path requires strict alignment and count multiples of four. Response length handling trusts firmware enough to compute available bytes but clamps to RX buffer capacity.

## Test/Build Signals
Compile coverage comes from transports selecting `ARM_SCMI_HAVE_SHMEM`. Runtime signals include successful `devm_ioremap()`, no "misconfigured SCMI shared memory" errors, no free-channel timeout warnings, and correct response payloads across mailbox/SMC/OP-TEE static paths.
