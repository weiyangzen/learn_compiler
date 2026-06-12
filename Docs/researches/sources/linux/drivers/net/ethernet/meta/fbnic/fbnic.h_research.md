# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic.h

## Purpose
This is the central shared header for the fbnic driver. It defines the main device state, low-level CSR access helpers, firmware access helpers, interrupt constants, self-test return codes, driver-wide prototypes, and board/info metadata.

## Important APIs/Data Structures
`struct fbnic_dev` is the core device object. It stores Linux device/netdev/devlink/debugfs/hwmon handles, MMIO CSR bases, MAC ops, MSI-X vector assignments, NAPI IRQ naming state, service work, firmware mailboxes and capabilities, completion slots, firmware TX lock, heartbeat timestamps, PCI tuning values, TCAM shadow copies, queue capacity, PTP clock/time state, PMD state, hardware stats, firmware time/log data, MDIO bus, and pause timeout.

Inline helpers include `fbnic_present()` for CSR BAR presence, `fbnic_wr32()` for guarded MMIO writes, `fbnic_wrfl()` for write flush via a spare read, and `fbnic_rmw32()` for read/modify/write. Macros map `wr32`, `rd32`, and `wrfl` to these helpers and define firmware CSR access aliases. `enum fbnic_msix_self_test_codes` enumerates MSI-X self-test results. `enum fbnic_boards` and `struct fbnic_info` describe supported boards and PCI BAR/queue capabilities.

## Control Flow
The header contains inline MMIO control flow: writes are skipped if `uc_addr0` is absent, flushes read `FBNIC_MASTER_SPARE_0`, and read-modify-write masks then ORs caller values. Function prototypes outline driver lifecycle flows across devlink allocation/registration, firmware mailbox setup, hwmon registration, MAC IRQ request/free, NAPI IRQ handling, generic IRQ allocation, debugfs setup, RPC reset, MDIO creation, CSR dumps/tests, and TX/RX interrupt moderation configuration.

## Dependencies
It includes kernel interrupt, IO, PTP clock, type, and workqueue headers plus fbnic private headers for CSR, firmware, firmware log, hardware stats, MAC, and RPC. It depends on netdevice, devlink, PCI, mii_bus, and many fbnic-specific TCAM/stat structures supplied by included headers.

## Integration Points
Nearly every fbnic source file includes this header to access `struct fbnic_dev` and shared helpers. `fbnic_csr.c` uses `rd32()` and exports CSR dump/test functions declared here. PCI probe code allocates and initializes `fbnic_dev`; netdev, IRQ, MAC, firmware, hwmon, debugfs, MDIO, time, and TX/RX modules fill or consume specific fields.

## Risks
`fbnic_dev` is broad shared mutable state, so lock ownership matters: firmware TX queue uses `fw_tx_lock`, time fields use `time_lock`, and MMIO base presence is read with `READ_ONCE`. `fbnic_wr32()` silently skips writes when the device is absent, so callers must decide whether absence is expected. Shadow TCAM arrays and queue limits must match hardware constants. Changes to this header can cause wide rebuilds and cross-module ABI churn.

## Test/Build Signals
Build coverage is broad because all driver objects depend on this header. Runtime signals include successful PCI probe, CSR read/write operation, firmware mailbox and heartbeat behavior, devlink health reports, IRQ allocation and MSI-X self-tests, PTP registration, MDIO creation, and clean device removal with MMIO access guarded after teardown.
