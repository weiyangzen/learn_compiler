# Research: sources/linux/drivers/net/ethernet/broadcom/asp2/bcmasp.c

## Purpose

`bcmasp.c` is the ASP 2.0 platform-driver core. It owns device-tree matching, platform probe/remove/shutdown/PM, top-level interrupts, shared ASP core initialization, clock control, Wake-on-LAN interrupt enablement, multicast destination-address filter management, network wake-filter allocation/programming, and creation/destruction of per-port interfaces.

## Important APIs/data structures

The central object is `struct bcmasp_priv`, defined in `bcmasp.h`, containing the platform device, clock, IRQs, MMIO base, interface list, filter tables, locks, and platform variant data. `struct bcmasp_plat_data` supplies version-specific callbacks and capacities for ASP v2.1, v2.2, and v3.0.

Externally visible helpers include `bcmasp_enable_phy_irq()`, `bcmasp_enable_tx_irq()`, `bcmasp_enable_rx_irq()`, `bcmasp_flush_rx_port()`, `bcmasp_set_promisc()`, `bcmasp_set_allmulti()`, `bcmasp_set_broad()`, `bcmasp_set_oaddr()`, `bcmasp_set_en_mda_filter()`, `bcmasp_disable_all_filters()`, `bcmasp_core_clock_set_intf()`, `bcmasp_netfilt_*()`, and `bcmasp_enable_wol()`.

## Control flow

Probe allocates `bcmasp_priv`, obtains IRQ 0 and optional clock, maps the MMIO resource, sets a 40-bit coherent DMA mask, initializes locks/lists, reads match data, enables clocks, selects the main clock, masks and clears interrupts, requests the main IRQ, populates MDIO child nodes, initializes the ASP core, allocates MDA and network filter tables, initializes filters, initializes WOL IRQ support, then iterates `ethernet-ports` child nodes and calls `bcmasp_interface_create()` for each. After interfaces are created, it drops clocks until each netdev open manages them, then registers each netdev.

The main ISR reads unmasked `ASP_INTR2_STATUS`, clears it, and dispatches per-interface RX, TX, and PHY events. RX/TX events disable their interrupt source and schedule the relevant NAPI instance; internal PHY events call `phy_mac_interrupt()`.

Suspend calls each interface suspend hook, re-enables the shared clock long enough to disable the TX clock and switch to the slow clock, then disables the clock. Resume switches back to the main clock, reinitializes shared core/filter state, disables clocks for netdev ownership, then resumes each running interface.

## Dependencies

The file depends on `bcmasp.h` for shared structs and core I/O accessors and `bcmasp_intf_defs.h` for per-interface register offsets. It uses platform device, OF, OF platform population, clocks, interrupts, DMA mask setup, phylib MAC interrupts, and PM wakeup APIs.

## Integration points

`bcmasp_of_match` binds compatible strings `brcm,asp-v2.1`, `brcm,asp-v2.2`, and `brcm,asp-v3.0`. `bcmasp_mdio_of_match` populates matching MDIO child devices. Per-port netdevs are delegated to `bcmasp_intf.c`, and ethtool wake-filter requests from `bcmasp_ethtool.c` use the network filter allocation and release helpers here.

## Risks

Wake filters consume two adjacent hardware filter slots and must start at an even slot; allocation and reporting intentionally skip the paired second slot. Filter tables are shared across ports, so MDA operations use `mda_lock` and network filters use `net_lock`. Core clocks are shared, with scratch-register state used to decide when disabling one port should also disable shared TX/RX clocks. PM paths reinitialize filters because hardware can lose context in deep sleep, so software and hardware filter state must stay synchronized.

## Test/build signals

Build with `CONFIG_BCMASP` should link this file into `bcm-asp`. Runtime signals include successful OF match, MMIO mapping, 40-bit DMA mask setup, IRQ request, MDIO child population, interface creation, netdev registration, and "Initialized N port(s)" logging. Functional tests should cover RX/TX interrupt scheduling, internal PHY IRQs, WOL enable/disable reference counting across multiple ports, suspend/resume with and without WOL, and ethtool wake-filter insertion/deletion.
