# Research: sources/linux/drivers/soc/qcom/smp2p.c

## Purpose
`smp2p.c` implements Qualcomm Shared Memory Point-to-Point communication. It exposes inbound remote bits as nested IRQs and outbound local bits as `qcom_smem_state` providers, using paired SMEM items and mailbox or syscon IPC kicks to notify the remote processor.

## Important APIs/Data Structures
`struct smp2p_smem_item` is the shared memory wire layout: magic, version, feature flags, local/remote PIDs, entry counts, SSR flags, and up to 16 named 32-bit entries. `struct smp2p_entry` represents one inbound or outbound named entry, including value pointer, IRQ domain/rising/falling masks, SMEM state handle, and spinlock. `struct qcom_smp2p` stores inbound/outbound SMEM pointers, item IDs, PIDs, negotiation/SSR state, IPC mechanism, and entry lists.

Key functions include `qcom_smp2p_alloc_outbound_item()`, `qcom_smp2p_start_in()`, `qcom_smp2p_notify_in()`, `qcom_smp2p_intr()`, `smp2p_update_bits()`, and probe/remove.

## Control Flow
Probe reads `"qcom,smem"`, local/remote PIDs, IRQ, and either a mailbox channel or legacy `"qcom,ipc"` syscon tuple. It allocates the outbound SMEM item through `qcom_smem_alloc()` and initializes its header/version/features, then walks child nodes. Child nodes with `interrupt-controller` become inbound entries with 32-line IRQ domains; other child nodes become outbound entries allocated in the local SMEM item and registered as SMEM states.

After child setup, the driver checks for already-created inbound entries, kicks the remote, requests a threaded IRQ, and enables wake-IRQ capability. On interrupt, it obtains the inbound SMEM item if needed, negotiates version/features, detects subsystem restart acknowledgement state, matches newly valid inbound entries, compares current values to `last_value`, and handles nested IRQs for enabled rising/falling bits. Outbound state updates modify the local shared value under spinlock and kick the remote when it changes.

## Dependencies
The driver depends on SMEM APIs from `smem.c`, SMEM state registry from `smem_state.c`, IRQ domains, mailbox client APIs, syscon/regmap fallback IPC, wake IRQ support, OF parsing, and tracepoints from `trace-smp2p.h`.

## Integration Points
Remote processors communicate by creating and updating SMEM items. Linux clients consume inbound entries as interrupts and outbound entries as `qcom_smem_state` phandles. Mailbox or syscon IPC provides notification. SSR acknowledgement feature negotiation coordinates restart-done/restart-ack flag toggling with supporting remotes.

## Risks
Protocol correctness depends on shared-memory ordering; `qcom_smp2p_kick()` uses a write barrier before notification, and outbound item initialization writes version last. Entry names are fixed 16-byte fields and matched by string copy/compare. The driver assumes no more than 16 entries and clears `out->valid_entries` on errors/remove, which affects the remote view. IRQ state depends on `last_value`; SSR restart handling resets cached inbound values to avoid stale edges. If mailbox acquisition fails for reasons other than `-ENOENT`, probe fails rather than falling back.

## Test/Build Signals
The driver registers with `module_platform_driver(qcom_smp2p_driver)` for `"qcom,smp2p"`. Runtime signals include successful SMEM allocation/get, registered IRQ domains for inbound entries, registered SMEM states for outbound entries, handled nested IRQs on remote bit changes, and tracepoints for updates/notifications/SSR ack. Build coverage requires SMEM, SMEM state, mailbox, irqdomain, regmap/syscon, and wake IRQ support.
