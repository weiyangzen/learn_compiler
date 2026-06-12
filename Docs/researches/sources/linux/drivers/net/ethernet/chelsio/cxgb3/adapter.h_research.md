# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/adapter.h

## Purpose

`adapter.h` defines the private OS-facing adapter, port, and SGE queue structures for the Chelsio T3 `cxgb3` driver. It should be included through `common.h`, and it binds hardware resources, net devices, queues, work items, interrupt vectors, and offload state into one adapter model.

## Important APIs/data structures

`struct port_info` stores per-port state: adapter backpointer, SGE queue-set mapping, port ID, PHY, MAC, link configuration, iSCSI fields, and link-fault state.

SGE structures include `struct sge_fl` for free-buffer lists, `struct sge_rspq` for response queues, `struct sge_txq` for TX queues, `struct sge_qset` for a complete queue set with NAPI, free lists, response queue, TX queues, timers, and stats, and `struct sge` for all queue sets plus a register lock.

`struct adapter` stores the `t3cdev`, PCI/MMIO handles, registered/open device maps, flags, parameters, interrupt stats, MSI-X metadata, SGE/MC7/MC5 module state, port netdevs, delayed/work items, debugfs root, locks, and emergency SKB.

Inline helpers include `t3_read_reg`, `t3_write_reg`, `adap2pinfo`, `phy2portid`, `tdev2adap`, and `offload_running`.

## Control flow

The header has no standalone runtime flow, but it defines how runtime code navigates state: interrupts and NAPI operate on `sge_qset`; TX/RX paths use free lists, response queues, and TX queues; PHY events map back to port IDs through `phy2portid`; offload code maps `t3cdev` back to `struct adapter`; workqueue tasks coordinate deferred external interrupt, fatal error, link fault, and doorbell handling.

## Dependencies

The file depends on Linux PCI, spinlock, interrupt, timer, cache, mutex, bitops, MMIO, networking, `t3cdev.h`, and types from `common.h` such as `adapter_params`, `cphy`, `cmac`, `link_config`, `mc5`, and `mc7`.

## Integration points

This is the shared structure contract for `cxgb3_main`, SGE, hardware, offload, MAC, PHY, and management TX code. Declared functions connect to OS callbacks, link/fault notifications, SGE lifecycle, Ethernet TX, management TX, qset allocation, and EDC firmware retrieval.

## Risks

Many fields are shared between interrupt context, NAPI, workqueues, and netdev operations, so lock ownership is critical. Queue index, generation, and credit fields must stay synchronized with hardware context programming. `phy2portid` only distinguishes port 0 versus port 1, matching `MAX_NPORTS = 2`; future expansion would require care. The header is private but broad, increasing coupling across driver objects.

## Test/build signals

Build validation is broad because most `cxgb3` objects include this state through `common.h`. Runtime signals include successful PCI probe, MSI/MSI-X setup, qset allocation, NAPI RX/TX operation, clean queue stop/restart counters, workqueue execution, link fault handling, and offload transmit behavior.
