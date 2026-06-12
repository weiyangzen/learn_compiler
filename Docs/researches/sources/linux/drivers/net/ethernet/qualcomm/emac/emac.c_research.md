# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac.c

## Purpose
This is the main Qualcomm EMAC platform/netdev driver. It probes resources, clocks, external PHY, internal SGMII, rings, NAPI, interrupts, netdev operations, statistics, reset work, shutdown, and remove paths for the Gigabit Ethernet MAC.

## Important APIs/Data Structures
- `struct emac_adapter` from `emac.h` is the central private state.
- `emac_probe()` allocates and registers the Ethernet device.
- `emac_open()`/`emac_close()` implement netdev up/down.
- `emac_isr()` handles MAC interrupts and schedules NAPI or reset work.
- `emac_napi_rtx()` drains RX work and re-enables RX interrupts.
- `emac_reinit_locked()` coordinates MAC down, SGMII reset, and MAC up under `reset_lock`.
- `emac_update_hw_stats()` and `emac_get_stats64()` read hardware counters and present Linux stats.
- `emac_netdev_ops` connects Linux netdev callbacks to the EMAC implementation.

## Control Flow
Probe sets DMA mask, allocates `net_device`, initializes locks and defaults, maps base/CSR resources, enables phase-1 clocks, configures the external PHY and internal SGMII, enables phase-2 clocks, sets feature/MTU limits, initializes work/rings/NAPI, and registers the netdev. Open requests the core IRQ, allocates rings, opens SGMII, then brings the MAC up. ISR disables interrupts, reads status, schedules reset work on error bits, schedules NAPI for RX, processes TX completions, logs overflow, and restores the interrupt mask. Close disables SGMII, takes MAC down, frees rings and IRQ. Remove unregisters netdev, tears down NAPI/clocks/MDIO/SGMII mappings, and frees state.

## Dependencies
The file uses Linux netdevice, platform, PHY, ACPI/OF, IRQ, clock, DMA, and module infrastructure. It depends on sibling EMAC files through `emac-mac.h`, `emac-phy.h`, and `emac-sgmii.h` for rings, MAC programming, MDIO/PHY setup, and internal PHY handling.

## Integration Points
It is registered as platform driver `"qcom-emac"` and matches DT `qcom,fsm9900-emac` or ACPI `QCOM8070`. It integrates with Linux PHY ioctls, ethtool setup, NAPI, the platform clock/reset model, MDIO bus registration from `emac-phy.c`, and SGMII operation tables from `emac-sgmii.c`.

## Risks
The driver uses several staged resources; probe unwind must keep clock, MDIO, NAPI, and SGMII ownership balanced. `emac_remove()` calls `free_irq()` even though `emac_close()` also frees the IRQ when the netdev was opened, so lifecycle assumptions around registered/open devices need care. Reset work may race with close/remove unless `reset_lock`, work cancellation, and interrupt disablement are sufficient. Hardware stats are accumulated by reading clear-on-read style counters, so concurrent readers must hold the stats lock.

## Test/Build Signals
Build with `CONFIG_QCOM_EMAC` and relevant OF/ACPI support. Runtime signals include successful platform probe, netdev registration, hardware ID/version log, successful `ip link set up`, NAPI RX/TX traffic, stable stats from `ip -s link`, and reset recovery after injected TX timeout or error interrupt.
