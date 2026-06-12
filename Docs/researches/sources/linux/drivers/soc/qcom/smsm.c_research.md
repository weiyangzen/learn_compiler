# Research: sources/linux/drivers/soc/qcom/smsm.c

## Purpose
Implements the Qualcomm Shared Memory State Machine (SMSM), a shared-memory bit-state transport used by local and remote processors. The driver exposes the local host's SMSM entry through the qcom smem-state API and maps remote SMSM entries into nested IRQ domains so consumers can subscribe to bit transitions.

## Important APIs/Data Structures
- `struct qcom_smsm` owns SMEM state pointers, host/entry arrays, local host index, spinlock, and mailbox client state.
- `struct smsm_entry` models one SMSM state entry, including remote state pointer, subscription row, IRQ domain, enabled/rising/falling bitmaps, and `last_value`.
- `struct smsm_host` stores either mailbox channel data or legacy syscon IPC register data used to kick remote hosts.
- `smsm_state_ops.update_bits = smsm_update_bits` is the outward-facing smem-state operation.
- `smsm_irq_chip` and `smsm_irq_ops` implement nested IRQ masking, unmasking, edge type selection, line-level querying, and IRQ-domain mapping.

## Control Flow
`qcom_smsm_probe()` allocates driver state, reads optional size info from SMEM item 419, allocates entry/host arrays, finds the child node exposing `#qcom,smem-state-cells`, parses `qcom,local-host`, and resolves per-host kick mechanisms via mailbox first or `qcom,ipc-N` syscon fallback. It then allocates/acquires the shared state vector and interrupt mask matrix from SMEM, registers the local smem-state provider, and creates nested IRQ domains for child nodes marked `interrupt-controller`.

`smsm_update_bits()` serializes local state read/modify/write with a spinlock, computes changed bits, writes the local SMEM word, orders the write with `wmb()`, then scans the subscription row and kicks subscribed hosts by mailbox or syscon write. Incoming remote interrupts call `smsm_intr()`, which compares the remote state against `last_value`, filters enabled bits, and dispatches nested IRQs for configured rising/falling edges. Remove tears down IRQ domains, frees mailbox channels, and unregisters the smem-state handle.

## Dependencies
Depends on Qualcomm SMEM (`qcom_smem_alloc/get`), qcom smem-state registration, Linux mailbox framework, regmap/syscon, OF child-node parsing, IRQ domains, nested IRQ handling, spinlocks, and MMIO-style `readl/writel` access to SMEM mappings.

## Integration Points
- Device tree compatible: `qcom,smsm`.
- Child node with `#qcom,smem-state-cells` supplies the local smem-state provider.
- Child interrupt-controller nodes provide remote entry IDs through `reg` and parent interrupts through OF IRQ parsing.
- Remote kicks use mailbox channels by index or legacy `qcom,ipc-%d` phandle/index properties.
- Consumers use the registered smem-state provider and nested IRQ mappings rather than calling this driver directly.

## Risks
Subscription indexing must match firmware's entry-major SMEM matrix layout; wrong `qcom,local-host`, host count, or entry count can corrupt subscriptions or miss kicks. The driver assumes 32 state bits per entry and edge-trigger configuration only. Mailbox parse failures fall back to syscon IPC, so DT mistakes can silently choose a legacy path if a `qcom,ipc-N` property exists. Shared-memory ordering relies on the explicit `wmb()` before remote notification.

## Test/Build Signals
Build coverage comes from enabling the Qualcomm SMSM platform driver and qcom SMEM/smem-state support. Runtime signals include successful probe, absence of SMEM allocation/acquisition errors, created IRQ domains for remote entries, mailbox/syscon kick behavior, and remote nested IRQ delivery on SMSM bit changes.
