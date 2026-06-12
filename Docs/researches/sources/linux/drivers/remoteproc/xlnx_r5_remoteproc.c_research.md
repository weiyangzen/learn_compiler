# Research: sources/linux/drivers/remoteproc/xlnx_r5_remoteproc.c

## Purpose

This file implements the Xilinx ZynqMP, Versal, and Versal Net R5/R52 remoteproc driver. It discovers RPU cluster mode, creates one remoteproc instance per active core, configures TCMs and power domains through Xilinx platform management firmware, registers TCM/SRAM/reserved-memory carveouts, supports mailbox/IPI virtqueue kicks, and can attach to already running firmware through a shared resource-table descriptor.

## Important APIs/Data Structures

- `enum zynqmp_r5_cluster_mode` represents split, lockstep, and currently unsupported single-CPU mode values.
- `struct mem_bank_data` describes TCM banks, including physical address, device address, size, power-domain ID, and name.
- `struct zynqmp_sram_bank` describes optional SRAM carveouts.
- `struct mbox_info` stores mailbox buffers, TX/RX channels, client callback, work item, and owning R5 core.
- `struct rsc_tbl_data` is the packed firmware-to-host descriptor containing magic values, resource-table size, and resource-table address.
- `struct zynqmp_r5_core` owns per-core rproc state, resource-table mapping, SRAM/TCM arrays, power-domain ID, and optional mailbox.
- `struct zynqmp_r5_cluster` owns mode, core count, and core array.
- `zynqmp_r5_rproc_ops` wires remoteproc ELF loading, parsing, prepare/unprepare, start/stop, kick, attach, detach, and loaded resource-table lookup.

## Control Flow

`zynqmp_r5_remoteproc_probe()` allocates the cluster, populates child devices, stores driver data, and calls `zynqmp_r5_cluster_init()`. Cluster initialization parses `xlnx,cluster-mode`, validates split or lockstep mode, selects TCM mode, creates child rproc cores, optionally sets up mailboxes, and calls `zynqmp_r5_core_init()`.

`zynqmp_r5_core_init()` gets TCM bank definitions either from child `reg` and `power-domains` properties or from hardcoded ZynqMP compatibility tables. It reads each core power domain, programs RPU mode, programs TCM configuration where applicable, and parses optional SRAM phandles.

Remoteproc `prepare()` powers on and registers TCM carveouts, memory-region carveouts, and SRAM carveouts. `start()` picks LOVEC or HIVEC boot memory from `rproc->bootaddr`, optionally requests the RPU node, and starts the core with `zynqmp_pm_request_wake()`. `stop()` releases or force-powers down the RPU depending on platform-management API availability. `unprepare()` releases TCM power-domain nodes.

Mailbox receive callbacks copy bounded IPI data, acknowledge the RX channel, and schedule work that scans registered remoteproc notify IDs. Kicks send the virtqueue ID over the TX mailbox. Attach mode is entered when `zynqmp_r5_get_rsc_table_va()` validates an existing resource-table descriptor in the first memory region.

## Dependencies

The driver depends on the Linux remoteproc core, OF/platform device handling, Xilinx firmware PM APIs, mailbox APIs, reserved memory helpers, DMA mask setup, ELF remoteproc helpers, and ZynqMP IPI message types.

## Integration Points

- OF compatibles are `xlnx,versal-net-r52fss`, `xlnx,versal-r5fss`, and `xlnx,zynqmp-r5fss`.
- Device tree properties include `xlnx,cluster-mode`, optional `xlnx,tcm-mode`, child `power-domains`, optional child `reg`, optional `sram`, optional `memory-region`, and optional `mboxes`/`mbox-names`.
- Xilinx PM firmware controls RPU mode, TCM combination, RPU power wake/release, TCM node access, and fallback force powerdown.
- Remoteproc users interact through standard ELF load, boot, shutdown, attach, detach, coredump, and virtio notification flows.

## Risks

- Single-CPU mode is enumerated but rejected by cluster initialization.
- Backward-compatible hardcoded TCM tables must stay consistent with legacy ZynqMP device trees.
- `zynqmp_r5_get_rsc_table_va()` returns early on invalid magic without unmapping the descriptor mapping, which is a resource-management risk.
- Mailbox setup failure is non-fatal, so firmware relying on rpmsg notifications may silently lack kick/interrupt support except for warnings.
- Shutdown frees mailbox state after shutdown/detach, and normal cleanup also frees mailboxes; lifetime expectations around shutdown paths must be checked carefully.

## Test/Build Signals

Build requires Xilinx firmware, mailbox, remoteproc ELF, OF reserved memory, and platform device support. Runtime signals include successful RPU/TCM PM calls, TCM and reserved-memory carveout creation, valid IPI mailbox requests where expected, `rproc_add` success per active core, and correct detached state when a valid resource-table descriptor is present. There are no local unit tests in this file.
