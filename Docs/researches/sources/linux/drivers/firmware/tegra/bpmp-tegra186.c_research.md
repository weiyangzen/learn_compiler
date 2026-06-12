# Research: sources/linux/drivers/firmware/tegra/bpmp-tegra186.c

## Purpose
This file implements the BPMP transport operations for Tegra186-family SoCs and newer SoCs that share the same IVC plus HSP mailbox communication model. It provides channel setup, reset, doorbell signaling, and message readiness/post/ack callbacks for the BPMP core.

## Important APIs and Data Structures
`struct tegra186_bpmp` stores the parent BPMP pointer, TX/RX shared-memory backing, optional gen_pool SRAM allocations, physical addresses, and an HSP mailbox client/channel. The exported operation table is `tegra186_bpmp_ops`. Key helpers include `tegra186_bpmp_channel_init()`, `tegra186_bpmp_channel_reset()`, `tegra186_bpmp_setup_channels()`, `tegra186_bpmp_dram_init()`, `tegra186_bpmp_sram_init()`, and `tegra186_bpmp_ring_doorbell()`.

## Control Flow
Initialization allocates private state, sets up channels from a reserved-memory DRAM region or from two `"shmem"` gen_pool SRAM pools, requests the mailbox channel, and resets all IVC channels until the state machine establishes synchronization with BPMP. Channel readiness uses `tegra_ivc_read_get_next_frame()` or `tegra_ivc_write_get_next_frame()` and clears iosys maps when unavailable. Posting and acknowledgement advance the IVC ring. Mailbox RX callbacks call the BPMP core RX handler.

## Dependencies
The file depends on Tegra IVC helpers, mailbox framework, genalloc, reserved-memory parsing, iosys maps, and BPMP ABI message sizing. It is selected for Tegra186, Tegra194, Tegra234, and Tegra264 by the Makefile.

## Integration Points
`bpmp.c` calls `tegra186_bpmp_ops` through its SoC descriptor. The transport supplies all channel operations used by `tegra_bpmp_transfer()`, `tegra_bpmp_transfer_atomic()`, incoming MRQ handling, and resume. Doorbells use the HSP mailbox to notify BPMP after IVC state or message transitions.

## Risks
DRAM/SRAM channel layout assumes 4 KiB TX and RX regions and per-channel offsets derived from `tegra_ivc_total_queue_size()`. Reset loops spin until `tegra_ivc_notified()` stops returning an error, so broken firmware synchronization can hang initialization or resume. Cleanup must free gen_pool SRAM allocations only when SRAM pools were used. Mailbox availability is mandatory after shared memory is configured.

## Test and Build Signals
Build coverage requires `CONFIG_TEGRA_IVC`, mailbox support, and the relevant `CONFIG_ARCH_TEGRA_*_SOC` selections. Runtime signals include successful reserved-memory or SRAM setup, HSP mailbox request, BPMP ping through the core driver, correct RX interrupt handling, and channel reset after resume.
