# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_main.c

## Purpose
`mlxbf_gige_main.c` is the main platform/netdev driver for BlueField Gigabit Ethernet. It handles SKB DMA alignment, MAC initialization, port reset, netdev open/stop, ioctl and RX mode operations, statistics, PHY link adjustment, probe/remove/shutdown, and platform driver registration.

## Important APIs And Data Structures
- `mlxbf_gige_alloc_skb()` allocates SKBs aligned so DMA does not cross a 4 KB boundary.
- Netdev operations include open, stop, start_xmit through `mlxbf_gige_start_xmit()`, ioctl, set_rx_mode, and get_stats64.
- `mlxbf_gige_link_cfgs[]` maps hardware versions to PHY setup, adjust-link callbacks, and PHY interface modes.
- Probe fills `struct mlxbf_gige` with MMIO mappings, IRQs, queue sizes, hardware version, MDIO/PHY resources, netdev features, and ethtool ops.

## Control Flow
Probe allocates a netdev, maps platform resources, reads hardware version, initializes locks and queue sizes, initializes MDIO, connects the PHY, initializes the MAC address from hardware or a random fallback, and registers the netdev.

Open enables the port, caches counters that clean-port will clear, triggers a clean-port reset, resets receive polarity, starts the PHY, initializes TX then RX DMA rings, installs/enables NAPI, starts the queue, requests IRQs, enables MAC filters and multicast, then enables selected interrupt bits after a memory barrier. Stop disables interrupts, stops the queue and NAPI, frees IRQs, stops the PHY, deinitializes RX/TX, caches stats, and cleans the port.

Set-rx-mode toggles promiscuous hardware range matching only when the requested state changes. Shutdown and remove route through netdev unregister and cleanup paths.

## Dependencies
- Platform/ACPI, DMA mapping, netdev, PHYLIB, NAPI, interrupt, and module subsystems.
- Internal RX/TX/IRQ/MDIO/ethtool helpers declared in `mlxbf_gige.h`.
- Register definitions and hardware-version constants from `mlxbf_gige_regs.h`.

## Integration Points
- Platform driver matching binds ACPI-described BlueField GigE devices.
- PHYLIB integration uses MDIO probing from `mlxbf_gige_mdio.c` and hardware-version-specific link callbacks.
- RX/TX paths rely on queue state and SKB alignment provided here.
- Ettool ops and stats expose state initialized and maintained by main/open/stop paths.

## Risks
- Open error unwinding spans PHY, TX, RX, NAPI, and IRQ resources; missing one step can leak DMA memory or leave hardware enabled.
- Clean-port resets clear hardware counters and receive polarity, so cached stats and `valid_polarity` must be maintained carefully.
- DMA alignment assumptions in `mlxbf_gige_alloc_skb()` are critical for both RX buffers and TX bounce allocations.
- Probe must pick the correct BF2/BF3 link and MDIO configuration from hardware version.

## Test/Build Signals
- Build signals include platform driver registration and netdev ops resolving with all composite objects.
- Runtime validation includes probe/remove, repeated link up/down, `ip link set up/down`, PHY link changes, RX/TX traffic, promiscuous toggles, and shutdown.
- Error-path testing should inject allocation, IRQ, MDIO, and PHY failures during probe/open.
