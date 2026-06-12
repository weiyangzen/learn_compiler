# Research: sources/linux/drivers/net/wireless/ath/wil6210/netdev.c

## Purpose

`netdev.c` owns wil6210 netdevice and virtual-interface allocation, registration, teardown, NAPI poll functions, and netdevice open/stop operations. It bridges Linux networking entry points to the driver's core up/down and TX/RX paths.

## Important APIs and Data Structures

- `wil_has_other_active_ifaces()` and `wil_has_active_ifaces()` inspect VIF activity by `IFF_UP` or carrier state.
- Netdevice ops `wil_open()` and `wil_stop()` manage first-interface bring-up and last-interface shutdown.
- `wil_netdev_ops` registers open, stop, start_xmit, MAC set, and address validation operations.
- NAPI poll functions handle legacy and EDMA RX/TX completion: `wil6210_netdev_poll_rx()`, `wil6210_netdev_poll_rx_edma()`, `wil6210_netdev_poll_tx()`, and `wil6210_netdev_poll_tx_edma()`.
- Allocation/registration APIs include `wil_if_alloc()`, `wil_if_free()`, `wil_if_add()`, `wil_if_remove()`, `wil_vif_alloc()`, `wil_vif_add()`, `wil_vif_remove()`, and `wil_vif_free()`.

## Control Flow

Opening a netdevice rejects debug/WMI-only modes, and if this is the first active interface it takes a runtime PM reference and calls `wil_up()`. Stopping checks whether it is the last active interface, then calls `wil_down()` and drops runtime PM. NAPI RX poll drains RX work and unmasks the relevant RX IRQ when below budget. NAPI TX poll drains TX completions across rings for legacy DMA or the TX status ring for EDMA, then unmasks TX IRQ. Allocation creates wiphy/netdevice/private VIF structures, initializes timers/work, assigns MIDs, and registration exposes netdev/wiphy objects.

## Dependencies

The file depends on Linux netdevice, rtnetlink, NAPI, timers, workqueues, cfg80211/wiphy objects, TX/RX helper functions, runtime PM wrappers, and core wil6210 lifecycle APIs from `main.c`.

## Integration Points

`pcie_bus.c` calls `wil_if_alloc()`, `wil_if_add()`, `wil_if_remove()`, and `wil_if_free()` during PCI probe/remove. `interrupt.c` schedules NAPI and relies on these poll functions to unmask IRQs. `main.c` assumes NAPI enable/disable and netdevice type state are managed here. P2P work and scan timers are initialized/deinitialized through VIF setup.

## Risks

First-open/last-stop logic must remain correct with multiple VIFs to avoid powering hardware down while another interface is active. NAPI completion must unmask the matching legacy or EDMA IRQ source, otherwise traffic stalls or interrupt storms can occur. VIF teardown must cancel timers and work before freeing netdev memory. MID allocation and removal must stay synchronized with cfg80211 registration and firmware VIF state.

## Test and Build Signals

Build signals include netdevice and NAPI API compatibility. Runtime signals include successful interface registration, first-open firmware bring-up, last-stop shutdown, multi-VIF add/remove behavior, RX/TX traffic through NAPI, clean `rmmod`/PCI remove, and no use-after-free reports from timers or work items after VIF deletion.
