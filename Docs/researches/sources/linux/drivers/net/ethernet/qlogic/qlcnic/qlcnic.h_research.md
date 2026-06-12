# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic.h

## Purpose

`qlcnic.h` is the central private header for the QLogic `qlcnic` driver. It defines driver versioning, firmware/flash constants, TX/RX descriptor formats, firmware command layouts, adapter and hardware state, statistics, mailbox command arguments, virtual NIC/eSwitch configuration structures, hardware operation tables, NIC operation tables, and inline dispatch wrappers.

The header is the glue between the generic driver files, 82xx support, 83xx/84xx support, SR-IOV paths, DCB code, ethtool, sysfs, firmware dump handling, and the packet IO path.

## Important APIs and Data Structures

- Descriptor and buffer structures include `struct cmd_desc_type0`, `struct rcv_desc`, `struct status_desc`, `struct qlcnic_cmd_buffer`, `struct qlcnic_rx_buffer`, `struct qlcnic_host_rds_ring`, `struct qlcnic_host_sds_ring`, `struct qlcnic_host_tx_ring`, and `struct qlcnic_recv_context`.
- Firmware and flash data structures include `struct uni_table_desc`, `struct uni_data_desc`, `struct qlcnic_flt_header`, `struct qlcnic_flt_entry`, `struct qlcnic_fdt`, and `struct qlcnic_fw_dump`.
- `struct qlcnic_hardware_context` stores BAR mappings, locks, PCI function identity, link state, operation mode, capabilities, interrupt table, firmware dump state, flash descriptor table, 83xx reset/IDC state, mailbox, register tables, and hardware-specific state.
- `struct qlcnic_adapter` stores the hardware context, netdev/PCI handles, RX/TX contexts, ring counts, flags, reset state, MAC state, VLAN bitmap, firmware pointer, stats, work items, filter hashes, and optional DCB/SR-IOV/eSwitch state.
- Firmware command structures include RX/TX context request/response layouts, NIC/eSwitch/PCI information records, mailbox argument containers, MAC/VLAN request types, and statistics records.
- `struct qlcnic_hardware_ops`, `struct qlcnic_nic_template`, and `struct qlcnic_mbx_ops` define the driver’s dispatch layers for hardware access, lifecycle/NAPI operations, and mailbox queue processing.
- Inline wrappers such as `qlcnic_issue_cmd()`, `qlcnic_fw_cmd_create_rx_ctx()`, `qlcnic_config_rss()`, `qlcnic_sre_macaddr_change()`, `qlcnic_enable_sds_intr()`, and `qlcnic_dev_request_reset()` route generic code to the installed operation tables.

## Control Flow

Probe and setup code allocate a `struct qlcnic_adapter`, attach a `struct qlcnic_hardware_context`, determine device generation from PCI IDs and revision state, and install generation-specific `hw_ops` and `nic_ops`. After that point, most generic paths call inline wrappers that dispatch through those tables.

Firmware startup and context creation use the mailbox command abstraction. Callers allocate `struct qlcnic_cmd_args`, fill request words according to command-specific layouts, issue the command through `hw_ops->mbx_cmd`, parse response words, and free the arguments.

RX/TX setup flows allocate software rings, DMA descriptor rings, and hardware contexts. RX context requests describe RDS and SDS rings; TX context requests describe command rings and consumer-index DMA. Firmware returns context IDs and CRB offsets, which are stored in ring structures for later producer/consumer updates and interrupt masking.

Packet IO flows use `cmd_desc_type0` descriptors for TX, `rcv_desc` for posted RX buffers, and `status_desc` for completions. The adapter and ring structures carry the software indexes, DMA mappings, and interrupt state needed by `qlcnic_io.c` and NAPI handlers.

Feature configuration flows, including RSS, LRO, MAC filters, promiscuous mode, link events, LED, diagnostics, eSwitch, and VNIC state, are normalized as wrapper calls that use `qlcnic_hardware_ops` or `qlcnic_nic_template` function pointers.

## Dependencies

The header includes core Linux kernel networking, PCI, firmware, ethtool, MII, timers, IRQ, VLAN, IO, and endian headers. It also depends on local headers `qlcnic_hdr.h`, `qlcnic_hw.h`, `qlcnic_83xx_hw.h`, and `qlcnic_dcb.h`.

Runtime dependencies include firmware mailbox protocols, CRB/register access helpers, DMA-mapped descriptor memory, interrupt allocation, workqueues, PCI error recovery, and optional SR-IOV/DCB support.

The header uses many compile-time configuration guards and external declarations. Optional hwmon declarations depend on `CONFIG_QLCNIC_HWMON`; SR-IOV and DCB behavior is split across separately compiled objects.

## Integration Points

- `qlcnic_main.c` owns probe/remove, netdev setup, attach/detach, reset, and state transitions using the structures and wrappers declared here.
- `qlcnic_83xx_hw.c` installs `qlcnic_hardware_ops` and `qlcnic_nic_template` entries for 83xx/84xx hardware.
- `qlcnic_ctx.c`, `qlcnic_hw.c`, and `qlcnic_83xx_hw.c` implement firmware context and mailbox operations described by this header.
- `qlcnic_io.c` consumes descriptor, ring, buffer, and interrupt fields for the data path.
- `qlcnic_ethtool.c`, `qlcnic_sysfs.c`, and `qlcnic_minidump.c` use statistics, dump templates, register-table accessors, diagnostics, LED, and link-setting helpers.
- SR-IOV and eSwitch code use `qlcnic_info`, `qlcnic_pci_info`, `qlcnic_npar_info`, `qlcnic_eswitch`, and function-mode helper predicates.

## Risks

- The hardware operation table is a large internal ABI. Missing function pointers or generation-inappropriate handlers can produce NULL dereferences or silently wrong hardware behavior.
- Many firmware response layouts are packed and manually decoded from `u32` mailbox words. Bit shifts, endian handling, or response-count mismatches can corrupt adapter state.
- `struct qlcnic_adapter` and `struct qlcnic_hardware_context` are shared across workqueues, IRQ handlers, NAPI, reset paths, diagnostics, and ethtool calls. Locking and state-bit discipline are essential.
- Some inline wrappers assume installed operations without NULL checks, while others check conditionally. New hardware variants must populate every required operation before generic code can run.
- Capability flags span multiple generations. Confusing 82xx, 83xx, 84xx, PF, VF, and maintenance-mode capabilities can expose unsupported offloads or control paths.

## Test and Build Signals

- Build coverage should include base `CONFIG_QLCNIC`, SR-IOV, DCB, and hwmon combinations because this header declares cross-object contracts for all of them.
- Probe tests should confirm correct PCI ID classification, operation-table installation, firmware version parsing, and default ring-count limits.
- Data-path tests should cover TX descriptor accounting via `qlcnic_tx_avail()`, RX buffer posting, interrupt enable/disable wrappers, checksum/TSO/LRO capabilities, VLAN filtering, and encapsulation offload predicates.
- Firmware-command tests should exercise context create/destroy, NIC/PCI info queries, RSS/LRO/coalescing configuration, MAC/VLAN changes, link events, and error responses.
- Reset and diagnostic tests should verify state bits such as `__QLCNIC_RESETTING`, `__QLCNIC_DEV_UP`, `__QLCNIC_DIAG_MODE`, mailbox readiness, firmware dump state, and PCI AER callbacks.
