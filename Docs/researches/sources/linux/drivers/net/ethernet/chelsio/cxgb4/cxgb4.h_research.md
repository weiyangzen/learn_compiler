# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4.h

## Purpose

This header is the central internal interface for the Chelsio T4/T5/T6 cxgb4 driver. It defines adapter, port, queue, offload, statistics, firmware, memory-window, filtering, and helper APIs used across the driver and by the CUDBG/CLIP files in this work item.

## Important APIs/data structures

- `struct adapter` is the primary device object, holding MMIO bases, PCI/device handles, mailbox/PF identity, flags, `adapter_params`, virtual resources, SGE state, ports, CLIP/L2T/SMT/filter/offload state, locks, debugfs, PTP, TC offload state, HMA, vmcore dump data, thermal state, and ethtool dump metadata.
- `struct port_info` records per-port VI, RSS, MDIO, firmware port type, link configuration, queues, stats, timestamping, scheduler, mirror, and DCB/FCoE conditional state.
- `struct sge`, `sge_rspq`, `sge_fl`, `sge_txq`, and queue wrapper structures define RX/TX/control/offload queue runtime state.
- `struct adapter_params` and nested structures describe chip, VPD, PCI, firmware, TP, SGE, resource, memory, and architecture-specific properties.
- Inline helpers include MMIO accessors, `netdev2pinfo()`, `netdev2adap()`, `adap2pinfo()`, chip/feature predicates, time conversions, mailbox wrappers, `hash_mac_addr()`, `init_rspq()`, and module-type checks.
- The prototype block exposes hardware operations for firmware, mailbox, memory windows, register access, RSS, TP/CIM/SGE, filters, MAC filters, queues, flash, VPD, PTP/offload, and netdevice integration.

## Control flow

As a header, this file mostly defines state and call contracts. Inline functions perform simple conversions and dispatch: MMIO reads/writes add register offsets to `adapter->regs`; mailbox wrappers call `t4_wr_mbox_meat*()` with sleeping or non-sleeping policy; netdevice helpers recover `port_info` and `adapter`; interrupt timer helpers decode response-queue parameters; feature predicates read adapter parameters.

## Dependencies

The header includes Linux netdevice, PCI, interrupt, list, spinlock, timer, vmalloc, rhashtable, timestamping, PTP, crash dump, thermal, and I/O APIs plus Chelsio hardware/firmware headers such as `t4_hw.h`, `t4_chip_type.h`, `cxgb4_uld.h`, and `t4fw_api.h`. Conditional sections depend on DCB, FCoE, TLS, IPsec, PCI SR-IOV, and thermal configuration.

## Integration points

All files in this cxgb4 subset include or depend on this header. `clip_tbl.c` uses `struct adapter`, `netdev2adap()`, firmware command wrappers, and `adapter->clipt`. CUDBG code uses adapter parameters, SGE queues, mailbox logs, memory-window APIs, firmware/cache helpers, register accessors, and vmcore dump state. The Makefile links many implementations of these prototypes into `cxgb4.o`.

## Risks

- `struct adapter` is broad and shared across many subsystems; layout or semantic changes have large blast radius.
- Inline MMIO helpers perform raw register access with no locking; callers must know the correct lock and ordering requirements.
- Many APIs have chip-generation differences hidden behind flags and helper predicates, so misuse can touch invalid registers.
- Conditional fields can change structure contents across kernel configs, requiring guarded users.

## Test/build signals

The strongest build signal is a full matrix build of cxgb4 with optional DCB/FCoE/TLS/IPsec/thermal/SR-IOV combinations. Runtime signals include successful probe, firmware attach, port bring-up, queue allocation, RSS/filter programming, offload registration, debug dump generation, and clean unload.
