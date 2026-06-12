# Research: sources/linux/drivers/net/ethernet/cavium/octeon/octeon_mgmt.c

## Purpose

This file implements the Cavium Octeon management Ethernet platform driver. It manages MIX/AGL hardware rings, NAPI receive processing, transmit cleanup, PHY link configuration, packet filtering, MTU limits, and hardware timestamp support for `mgmtN` netdevs.

## Important APIs/Data Structures

- `struct octeon_mgmt` is the per-netdev private state: MMIO/CSR bases, port/IRQ, Tx/Rx rings and DMA handles, SKB queues, NAPI, tasklet, PHY node, link cache, and resource ranges.
- `union mgmt_port_ring_entry` is the hardware ring descriptor with buffer address, length, completion/error code, and Tx timestamp bit.
- Netdev operations include open, stop, start_xmit, set_rx_mode, set_mac_address, `ndo_eth_ioctl`, change_mtu, optional poll_controller, and hwtstamp get/set.
- Ettool operations provide driver info, autoneg reset, link state, and PHY link ksettings.
- Platform driver probe/remove bind device-tree compatible `"cavium,octeon-5750-mix"`.

## Control Flow

- Probe allocates an Ethernet device, reads `cell-index`, maps MIX/AGL resources, initializes locks/SKB queues/NAPI/tasklet, gets MAC and PHY handles, sets DMA mask, and registers the netdev.
- Open allocates and DMA-maps Tx/Rx rings, resets hardware, programs ring bases, MAC filtering, MTU, MIX/AGL control, PHY mode, interrupts, RX frame controls, and link settings, then enables NAPI and queueing.
- RX interrupt disables RX IRQ and schedules NAPI. NAPI drains MIX input-ring completions, handles normal and split packets, updates stats, refills RX buffers, completes NAPI, and re-enables RX IRQ.
- Tx maps the SKB, enqueues a ring descriptor, updates stats, rings the output doorbell, and later cleans descriptors in a tasklet triggered by TX completion interrupts.
- Stop disables NAPI/queue/PHY, resets hardware, frees IRQ, purges SKB queues, unmaps rings, and frees ring memory.

## Dependencies

- Uses Linux platform, netdev, NAPI, PHY/OF MDIO, DMA mapping, interrupt, tasklet, ethtool, timestamping, and module APIs.
- Uses Octeon architecture CSR helpers and register unions from `<asm/octeon/...>`.
- Requires device-tree resources for MIX, AGL, AGL port control, IRQ, cell index, optional PHY, and MDIO support.

## Integration Points

- Integrates with Linux netdev as `mgmt%d`, with PHY state changes driving GMX speed/duplex/clock programming.
- Hardware timestamping uses Octeon PTP CSRs and netdev hwtstamp operations.
- Multicast/unicast/promiscuous modes are translated into AGL CAM entries and filter mode registers.
- `MODULE_SOFTDEP("pre: mdio-cavium")` expresses ordering with the Cavium MDIO provider.

## Risks

- RX split-packet handling copies and expands SKBs under `GFP_ATOMIC`; allocation failure drops the whole split packet and must drain remaining fragments.
- Ring DMA sync/unmap sizes must match allocation sizes. RX dequeue unmaps a fixed frame-sized range rather than the originally mapped per-MTU buffer size, which is worth auditing on DMA-debug builds.
- Link programming is model-specific and depends on CN5xxx/CN6xxx/pass1 workarounds; broad changes can regress older silicon.
- Tx timestamping assumes the SKB associated with a timestamped descriptor remains available until completion.
- Error paths in open must release only resources that were allocated before the failure.

## Test/Build Signals

- Build signal: `CONFIG_OCTEON_MGMT_ETHERNET` builds this file, with Octeon architecture headers and MDIO/PHY dependencies available.
- Runtime signal: `mgmtN` registration, successful `ndo_open`, RX packet delivery, Tx completions, PHY link messages, and ethtool link reporting validate core paths.
- Failure signal: request IRQ failure, PHY `-EPROBE_DEFER`, ring allocation failure, MIX/AGL BIST warnings, RX/TX error counters, or missing timestamp support indicate platform or hardware setup issues.
