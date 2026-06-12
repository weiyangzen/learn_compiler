# Research: sources/linux/drivers/net/ethernet/ti/davinci_emac.c

## Purpose

`davinci_emac.c` is the platform network driver for TI DaVinci-style EMAC hardware. It binds platform/DT resources, configures MAC registers, creates CPDMA channels, handles netdev open/stop/xmit/statistics, manages PHY link state, supports multicast filtering and interrupt coalescing, and registers the network interface.

## Important APIs/Data Structures

- `struct emac_priv` is the main per-netdev state: netdev/platform pointers, NAPI, MAC address, MMIO bases, CPDMA controller/channels, link/speed/duplex state, RX buffer size, coalescing settings, bus frequency, version/RMII flags, multicast hash state, PHY references, lock, and optional platform interrupt hooks.
- `emac_netdev_ops` wires Linux netdev operations: open, stop, start_xmit, set_rx_mode, set_mac_address, ioctl, tx_timeout, get_stats, and optional poll controller.
- `ethtool_ops` supports driver info, link state, coalescing get/set, timestamp info, and PHY link settings.
- CPDMA integration uses `cpdma_ctlr_create()`, `cpdma_chan_create()`, `cpdma_chan_submit()`, `cpdma_chan_process()`, and teardown APIs from `davinci_cpdma`.
- Probe data comes from `struct emac_platform_data`, OF properties, fixed-link/phy-handle parsing, and SoC match data.

## Control Flow

- `davinci_emac_probe()` gets the EMAC clock, allocates an Ethernet netdev, derives platform data from OF or board data, maps EMAC/control registers, prepares CPDMA register pointers and descriptor memory, creates TX/RX CPDMA channels, resolves IRQ and MAC address, adds NAPI, enables runtime PM, and registers the netdev.
- `emac_dev_open()` resumes runtime PM, initializes MAC/multicast state, preallocates and idle-submits RX SKBs, requests IRQs, enables hardware, starts CPDMA, connects PHY/fixed-link/first MDIO PHY or defaults to 100/full, then starts PHY if present.
- `emac_irq()` disables interrupts and schedules NAPI. `emac_poll()` reads interrupt vector bits, processes TX and RX CPDMA completions by quota, reports fatal host errors, then completes NAPI and reenables interrupts when work is below budget.
- TX path pads short frames, requests software timestamping, submits the SKB to CPDMA, and stops the netdev queue when TX descriptors are exhausted. TX completion wakes the queue and updates stats.
- RX completion either recycles on error or pushes the SKB to the network stack, updates stats, allocates a replacement SKB, and submits it back to RX CPDMA.
- `emac_dev_stop()` stops the queue, disables NAPI/interrupts, stops CPDMA, soft-resets hardware, disconnects PHY, frees IRQs, and releases runtime PM.

## Dependencies

- Linux netdev, ethtool, PHYLIB, OF/fixed-link, runtime PM, platform resources, clocks, NAPI, SKB, and MMIO APIs.
- TI CPDMA API from `davinci_cpdma.h`.
- Platform data and MAC-ID helpers from Linux TI/DaVinci support headers.
- Hardware register offsets and bit definitions are local to this file.

## Integration Points

- Binds compatible strings such as `ti,davinci-dm6467-emac`, `ti,am3517-emac`, and `ti,dm816-emac`.
- Integrates with DaVinci MDIO/PHY infrastructure through `phy-handle`, fixed-link, `phy_connect()`, and fallback scanning of a compatible MDIO node.
- Uses CPDMA completion callbacks to bridge hardware DMA descriptors to SKB ownership and netdev stats.
- Runtime/system PM call stop/open around suspend/resume when the netdev is running.

## Risks

- This snapshot shows duplicated log statements in some paths and should be checked for accidental duplicated source lines.
- Resource rollback in `emac_dev_open()` spans OF and non-OF IRQ enumeration; off-by-one errors here can leak or double-free IRQs.
- RX allocation failure after a successfully received packet returns without immediately replacing the descriptor, which can reduce RX ring depth under memory pressure.
- Fatal host error handling disables NAPI and stops the queue but does not perform a full recovery in `emac_poll()`.
- `davinci_emac_remove()` destroys CPDMA channels before `unregister_netdev()`, so remove ordering assumes the interface is already stopped or no concurrent netdev operation is active.

## Test/Build Signals

- Build coverage requires the DaVinci EMAC driver and CPDMA support enabled, with OF and non-OF paths if maintained.
- Runtime signals include successful netdev registration, IRQ request/free symmetry, RX/TX traffic under NAPI, PHY link changes updating MACCONTROL, multicast/promiscuous mode changes, ethtool coalescing, suspend/resume, and clean module/platform removal.
- Stress tests should include TX timeout, RX allocation pressure, descriptor exhaustion, no-PHY fallback, fixed-link, and fatal host error injection where possible.
