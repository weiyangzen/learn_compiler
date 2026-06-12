# Research: sources/linux/drivers/scsi/qla2xxx/qla_inline.h

## Purpose

`qla_inline.h` collects small, latency-sensitive helper routines for the qla2xxx Fibre Channel driver. The file is included by driver implementation files that need shared queue, SRB, firmware-resource, register, discovery-state, byte-order, DMA-list cleanup, and CPU-to-queue mapping helpers without adding separate call overhead. It is not a standalone interface; it depends on the qla2xxx driver object model from the surrounding headers and supplies inline glue for common command submission, mailbox completion, reset detection, and target/initiator queue-pair bookkeeping.

## Important APIs/Data Structures

The IOCB sizing helper `qla24xx_calc_iocbs()` computes how many Command Type 7 and Continuation Type 1 entries are needed for a given DSD count. It assumes one DSD fits in the base command entry and five more fit per continuation entry.

Register and interrupt helpers include `qla2x00_debounce_register()`, `qla2x00_poll()`, `qla2x00_isp_reg_stat()`, and `qla_pci_disconnected()`. These wrap low-level register reads, interrupt-handler dispatch, and EEH scheduling when PCI disconnect patterns are observed.

Byte-order helpers include `host_to_fcp_swap()` and `host_to_adap()`. They convert FCP command/LUN buffers and adapter-facing payloads into the ordering expected by firmware.

SRB lifecycle helpers include `qla2xxx_init_sp()`, `qla2xxx_get_qpair_sp()`, `qla2xxx_rel_qpair_sp()`, `qla2x00_get_sp()`, and `qla2x00_rel_sp()`. They initialize `srb_t`, bind it to `scsi_qla_host_t`, `qla_qpair`, and `fc_port_t`, manage qpair/VHA busy marks, use the qpair SRB mempool, and install warning callbacks after release.

Firmware resource helpers define resource bits `RESOURCE_IOCB`, `RESOURCE_EXCH`, `RESOURCE_FORCE`, and `RESOURCE_HA`, plus `qla_get_fw_resources()` and `qla_put_fw_resources()`. These update per-qpair and optional adapter-wide counters in `struct iocb_resource`, `struct qla_qpair::fwres`, and `struct qla_hw_data::fwres`.

Discovery and port helpers include `qla2x00_set_fcport_disc_state()`, `qla2x00_set_retry_delay_timestamp()`, `fcport_is_smaller()`, and `fcport_is_bigger()`. They update `fc_port_t` state, track previous discovery states via `shadow_disc_state`, honor SAM retry-delay status qualifiers, and compare WWPNs for deterministic ordering.

Queue mapping helpers include `qla_cpu_update()`, `qla_qpair_to_hint()`, `qla_mapq_nvme_select_qpair()`, `qla_mapq_init_qp_cpu_map()`, `qla_mapq_alloc_qp_cpu_map()`, and `qla_mapq_free_qp_cpu_map()`. They connect MSI-X CPU affinity, `ha->qp_cpu_map`, queue-pair hints, and NVMe queue selection.

## Control Flow

SRB allocation starts by marking the target qpair or VHA busy. If the busy mark fails, allocation returns `NULL`. On success, the helper allocates from the qpair mempool and initializes all basic SRB fields, including the reference counter and list node. Release reverses the busy marks and returns the SRB to the mempool.

Firmware resource acquisition first honors the global `ql2xenforce_iocb_limit` mode. In the default disabled mode it clears the resource request and succeeds. When enabled, it compares requested IOCBs and exchanges against the qpair soft limits, then aggregates usage across the base qpair and mapped queue pairs, and in strict mode also checks adapter-wide atomics. `RESOURCE_FORCE` skips the limit checks but still charges the resources. Release decrements the same qpair and adapter counters, using `qla_atomic_dtz()` so atomics do not underflow.

Discovery state changes update the visible `fcport->disc_state` immediately, then repeatedly compare-and-swap `shadow_disc_state` so the previous low-nibble state and new state are recorded atomically. The transition is logged with names from `port_dstate_str`.

Retry-delay handling exits quickly when no status qualifier is present, ignores unsupported scopes, and only sets a new timestamp when a current delay is not already active. Valid qualifiers are capped at sixty seconds and converted from 100 ms units to `jiffies`.

Queue CPU mapping allocates an array sized by `nr_cpu_ids`, reads PCI IRQ affinity for an MSI-X vector, maps every CPU in that affinity mask to the qpair, and records the first CPU as the queue-pair and MSI-X CPU id. NVMe queue selection then switches to the CPU-local qpair when available.

## Dependencies

This header includes `qla_target.h` and assumes the core qla2xxx definitions from the translation unit that includes it. It depends on driver structures such as `scsi_qla_host_t`, `struct qla_hw_data`, `struct qla_qpair`, `struct req_que`, `struct rsp_que`, `fc_port_t`, `srb_t`, `struct crc_context`, `struct dsd_dma`, and `struct iocb_resource`.

It uses Linux kernel primitives for atomics, lists, mempools, DMA pools, PCI driver data, completions, timers/jiffies, cpumasks, MSI-X affinity, and MMIO access. It also depends on qla2xxx macros and operations such as `IS_P3P_TYPE`, `IS_QLAFX00`, `IS_FWI2_CAPABLE`, `rd_reg_word`, `rd_reg_dword`, `wrt_reg_dword`, `QLA_QPAIR_MARK_BUSY`, `qla_vha_mark_busy`, `qla_schedule_eeh_work`, and `ha->isp_ops`.

## Integration Points

`qla_iocb.c` uses these helpers for IOCB sizing, FCP byte swapping, SRB allocation and release, marker construction, firmware-resource accounting, reset checks, and register disconnect handling. Other qla2xxx files use the same inline helpers around discovery state, mailbox completions, response polling, CPU queue maps, and DMA DSD cleanup.

The SRB helpers are the bridge between higher-level command allocation and the per-qpair request queues. The firmware resource helpers are consumed by SCSI and non-SCSI IOCB submission paths before ring entries are allocated. The PCI disconnect helpers integrate with the driver's EEH recovery workqueue. The queue CPU-map helpers integrate PCI IRQ affinity with NVMe queue routing.

## Risks

Several helpers assume callers already hold the correct qpair or hardware lock. For example, firmware-resource counters are normal integers at the qpair level and are only safe when the submission path serializes access. Mismatched lock context can overcommit or under-release firmware resources.

`qla2x00_set_fcport_disc_state()` indexes `port_dstate_str[state]` without validating the new state, while only the previous state lookup is bounded. Invalid state values would risk an out-of-bounds read.

Resource accounting has multiple modes and a forced path. If a caller sets `RESOURCE_FORCE` or forgets to call `qla_put_fw_resources()`, the qpair and adapter counters can drift and later submissions can fail with `-ENOSPC`.

`host_to_fcp_swap()` and `host_to_adap()` operate in 32-bit chunks and ignore trailing bytes. Callers must pass naturally aligned, four-byte-sized protocol buffers.

`qla2x00_clean_dsd_pool()` assumes every list element was allocated from `ha->dl_dma_pool` and with `kfree`-compatible metadata. Mixing list ownership would corrupt DMA-pool cleanup.

## Test/Build Signals

Build signals are mainly compile-time: this header must compile in every qla2xxx translation unit that includes it, and structure or macro drift in `qla_def.h`, `qla_target.h`, or firmware headers will surface as type and field errors.

Runtime signals include qla debug logs for discovery-state transitions, retry-delay throttling warnings, fatal logs for CPU map allocation failure, and PCI disconnect logs followed by EEH work scheduling. Resource-accounting regressions would show up as unexpected `-ENOSPC`, `-EAGAIN`, queueing failures, or leaked qpair `fwres` usage after command completion.

Relevant build coverage is the Linux kernel SCSI qla2xxx build with initiator, target, NVMe, DIF/DIX, multipqueue, and supported adapter-family options enabled, because this inline file contains family-specific branches for P3P, QLAFX00, FWI2, 83xx, 27xx, and 28xx hardware.
