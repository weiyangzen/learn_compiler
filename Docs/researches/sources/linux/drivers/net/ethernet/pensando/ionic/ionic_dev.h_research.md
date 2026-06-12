# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_dev.h

## Purpose
`ionic_dev.h` defines the Ionic driver's hardware-facing constants, ABI layout assertions, BAR/device state, queue and completion-queue structures, descriptor metadata, queue-space helpers, and prototypes for device-command, CMB, watchdog, and queue primitives.

## Important APIs/Data Structures
Constants set TX/RX descriptor limits, default ring sizes, fill thresholds, TSO descriptor needs, watchdog timing, interrupt coalescing defaults, doorbell deadlines, CMB stride encodings, and XDP MTU limits. `struct ionic_dev_bar` describes mapped PCI BARs. The many `static_assert()` checks validate firmware ABI structure sizes from `ionic_if.h`.

Core state structures include `struct ionic_devinfo`, `struct ionic_dev`, `struct ionic_buf_info`, `struct ionic_tx_desc_info`, `struct ionic_rx_desc_info`, `struct ionic_admin_desc_info`, `struct ionic_queue`, and `struct ionic_cq`. Inline helpers include `ionic_intr_init()`, `ionic_q_space_avail()`, and `ionic_q_has_space()`. Prototypes declare dev setup/teardown, devcmd builders, VF config, CMB allocation, CQ/Q initialization/service, heartbeat, doorbell work, and queue doorbell poke helpers.

## Control Flow
The header itself does not execute runtime flow, but it defines contracts used by `ionic_dev.c`, LIF setup, TX/RX datapath, admin queue handling, ethtool reconfiguration, and auxiliary RDMA support. Queue head/tail accounting in `ionic_q_space_avail()` drives descriptor posting decisions. ABI assertions fire at compile time before runtime if firmware-visible structures drift.

## Dependencies
The header depends on Linux atomic, mutex, workqueue, skbuff, BPF tracing, and Ionic firmware/register/API headers. It references XDP, page pool, SKB, DMA, MMIO, interrupt, and LIF concepts that are filled by other driver files.

## Integration Points
All major Ionic components use this header: PCI setup fills BARs and `struct ionic_dev`; LIF allocation creates `ionic_queue`/`ionic_cq` objects; TX/RX code fills descriptor metadata; ethtool validates descriptor limits; firmware/devlink code uses devcmd and dev info; RDMA auxiliary users can reserve CMB pages through APIs declared here and in `ionic_api.h`.

## Risks
This is a firmware ABI boundary. Static assertion changes must be intentional and synchronized with `ionic_if.h` and hardware firmware. Queue structures are cacheline-aligned and shared by NAPI/datapath/control paths; layout or locking changes can affect performance and correctness. Descriptor-count limits must remain compatible with firmware ring-size encodings. XDP MTU calculations depend on page size, headroom, VLAN header length, and shared-info alignment.

## Test/Build Signals
The strongest build signal is all `static_assert()` checks passing. Additional build signals are successful compilation across TX/RX, LIF, ethtool, dev, and auxiliary users. Runtime signals include correct queue-space accounting under wrap, successful interrupt initialization, CMB allocation, watchdog checks, and descriptor ring sizes accepted by firmware.
