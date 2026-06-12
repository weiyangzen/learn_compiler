# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_pci.c

## Purpose

This file is the PCI driver entry point for FBNIC. It registers the PCI device table, maps BARs, manages devlink and firmware resources, initializes MAC/MDIO/netdev/PTP, runs the periodic service task, and implements suspend/resume, shutdown, and PCI error recovery.

## Important APIs/Data Structures

- `fbnic_probe()` is the main initialization routine for supported Meta FBNIC ASIC devices.
- `fbnic_remove()` tears down netdev, PTP, HWMON, debugfs, devlink, firmware logging/mailbox, IRQs, and health resources.
- `fbnic_rd32()`, `fbnic_fw_rd32()`, and `fbnic_fw_wr32()` are CSR access helpers with all-ones failure detection that disables MMIO pointers and detaches the netdev.
- `fbnic_up()`, `fbnic_down()`, and `fbnic_down_noidle()` orchestrate runtime traffic state.
- `fbnic_service_task()` performs once-per-second maintenance: PMD training notification, stats refresh, pause-storm handling, firmware heartbeat/health, BMC RPC checks, and NAPI depletion checks.
- `fbnic_pm_ops` and `fbnic_err_handler` provide system sleep and PCI AER recovery hooks.

## Control Flow

Module init registers the PCI driver. Probe enables the PCI device, sets a 46-bit or 32-bit DMA mask, maps BAR 0 and BAR 4, allocates devlink-backed device state, creates health reporters, allocates IRQs, initializes the MAC, sets up firmware log/mailbox, registers devlink/debug/hwmon, snapshots hardware stats, creates MDIO and netdev, sets up PTP, and registers the netdev. Certain late failures enter init-failure mode and still return success so firmware updates remain available through devlink.

Open paths from netdev call into `fbnic_up()` after lower resource setup. The service task is scheduled while running and reschedules itself under RTNL if the netdev remains up. Suspend stops the netdev if needed, disables firmware logging/mailbox, frees IRQs, and nulls MMIO pointers. Resume restores MMIO, IRQs, MAC registers, firmware mailbox/logging, and optionally reopens and reattaches the netdev.

## Dependencies

The file depends on PCI, module, RTNL, and devlink kernel APIs. Driver-local dependencies include `fbnic.h`, driver info, hardware stats, netdev lifecycle, MAC, firmware, IRQ, devlink, debug, hwmon, MDIO, RPC, and phylink-related helpers declared through included headers.

## Integration Points

- Provides the CSR accessors used throughout the driver for hardware and firmware BARs.
- Starts/stops queue datapath functions from `fbnic_txrx.c`.
- Calls MAC init from `fbnic_mac.c`, MDIO creation from `fbnic_mdio.c`, netdev functions from `fbnic_netdev.c`, PTP from `fbnic_time.c`, and RPC recovery from `fbnic_rpc.c`.
- PCI error handlers share much of the PM suspend/resume path.

## Risks

- The all-ones MMIO detection disables CSR access globally; false positives would detach a working netdev, while false negatives would allow bad register reads to propagate.
- Init-failure mode intentionally returns zero after late probe failures, so callers must handle a device with devlink but no normal netdev.
- Service task locking combines RTNL, netdev locking, firmware health, stats, and BMC state; deadlock and ordering regressions are possible.
- PM/error recovery must restore BAR pointers before any CSR access and unwind mailbox/IRQ state correctly on failure.

## Test/Build Signals

- Build coverage should include PCI, devlink, PM sleep, and AER paths.
- Runtime signals include successful probe, netdev registration, devlink availability during init-failure mode, clean module unload, suspend/resume with a running interface, and AER slot reset recovery.
- Fault injection should exercise firmware crash detection, mailbox request failure, invalid DSN, MDIO/netdev/PTP late failures, and simulated all-ones MMIO reads.
