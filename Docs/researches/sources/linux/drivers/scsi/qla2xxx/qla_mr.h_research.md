# Research: sources/linux/drivers/scsi/qla2xxx/qla_mr.h

## Purpose
`qla_mr.h` defines the FX00/iSA hardware contract used by `qla_mr.c` and related qla2xxx code. It contains PCI identifiers, IOCB wire layouts, discovery payload structures, register offsets, interrupt and mailbox constants, helper macros for FX00 MMIO access, mailbox/request/response sizing, firmware states, timing policy, and the per-adapter `mr_data_fx00` state block.

## Important APIs/Data Structures
- IOCB formats: `cmd_type_7_fx00`, `sts_entry_fx00`, `multi_sts_entry_fx00`, `tsk_mgmt_entry_fx00`, `abort_iocb_entry_fx00`, `ioctl_iocb_entry_fx00`, and `fxdisc_entry_fx00`.
- Discovery and configuration payloads: `qlafx00_tgt_node_info`, `port_info_data`, `host_system_info`, `register_host_info`, and `config_info_data`.
- User/vendor ioctl formats: `qla_mt_iocb_rqst_fx00` and `qla_mt_iocb_rsp_fx00`.
- Hardware macros: `QLAFX00_SET_HST_INTR()`, `QLAFX00_CLR_HST_INTR()`, `QLAFX00_RD_INTR_REG()`, `QLAFX00_CLR_INTR_REG()`, `QLAFX00_SET_HBA_SOC_REG()`, `QLAFX00_GET_HBA_SOC_REG()`, `QLAFX00_ENABLE_ICNTRL_REG()`, `QLAFX00_DISABLE_ICNTRL_REG()`, `QLAFX00_RD_REG()`, and `QLAFX00_WR_REG()`.
- Adapter state: `mr_data_fx00` stores firmware/config strings, cached fcport, heartbeat/reset/temperature timers, host-info resend flags, extended I/O capability, and critical temperature threshold.

## Control Flow
This header has no executable flow, but it defines the packet and register grammar that controls FX00 execution. Request-side command, task management, abort, ioctl, and discovery IOCBs use `entry_type` constants to direct firmware behavior. Response-side status, multi-status, abort, and ioctl entries use matching type constants so the interrupt path can dispatch completion processing.

The register macros encode the flow for host-to-adapter signaling: write doorbell bits to `QLAFX00_HST_TO_HBA_REG`, read or clear adapter-to-host interrupt state at `QLAFX00_HBA_TO_HOST_REG`, manipulate interrupt-control state through `QLAFX00_HBA_ICNTRL_REG`, and access SoC reset/temperature/fabric registers through BAR-mapped MMIO. Timer and recovery code in `qla_mr.c` uses the interval and firmware state constants here to decide when to retry, reset, or recover.

## Dependencies
- Includes `qla_dsd.h` for `struct dsd64` and continuation data segment descriptors.
- Depends on common qla2xxx and Linux types made visible by including contexts: SCSI LUN layout, endian annotations, WWN sizes, bit macros, `fc_port_t` relationships, and register access helpers.
- The packed hardware payload structures depend on firmware ABI sizes and endian conventions; users must preserve layout.

## Integration Points
- `qla_mr.c` consumes almost every structure and constant here for mailbox discovery, IOCB building, interrupt decoding, reset, and timer policy.
- Shared qla2xxx code integrates through `mr_data_fx00` embedded in `struct qla_hw_data`, queue sizing constants, maximum target/LUN constants, and FX00-specific operation hooks.
- BSG/vendor command paths use the `qla_mt_iocb_*_fx00` structures to exchange firmware ioctl request and response metadata with userspace-facing FC BSG jobs.

## Risks
- Structure layout changes can break the firmware ABI. Field order, size, `__packed`, endian annotations, and reserved bytes are part of the hardware contract.
- Register offset or mask changes can affect reset, interrupt delivery, temperature reads, and mailbox signaling across all FX00 adapters.
- Constants such as queue lengths, mailbox counts, target bitmap size, and timeout intervals drive allocation and loop bounds; mismatches can cause memory corruption or incomplete discovery.
- `QLAFX00_GET_TEMPERATURE()` embeds a conversion formula directly in a macro, so changes need hardware validation rather than ordinary unit tests.

## Test/Build Signals
- Build signals are mostly compile-time: packet users in `qla_mr.c` must type-check and offsets must remain compatible with firmware expectations.
- Runtime validation should confirm mailbox register tests, FXDISC payload decoding, command/continuation IOCB submission, status and sense response parsing, interrupt enable/disable, SoC reset, and temperature reporting.
- Sparse/endian checking is useful because most hardware fields are `__le16`, `__le32`, or packed 64-bit DMA addresses.
