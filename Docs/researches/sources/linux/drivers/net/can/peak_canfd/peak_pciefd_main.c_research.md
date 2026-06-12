# Research: sources/linux/drivers/net/can/peak_canfd/peak_pciefd_main.c

## Purpose
`peak_pciefd_main.c` is the PCIe transport for PEAK-System PCAN PCIe/M.2 FD family cards. It handles PCI probe/remove, board/channel discovery, BAR register access, RX/TX DMA setup, IRQ handling, and implements the transport callbacks consumed by the shared `peak_canfd.c` uCAN layer.

## Important APIs/data structures
Important local structures are `pciefd_board` for board-wide BAR/PCI/channel state, `pciefd_can` for each CAN FD channel embedding `peak_canfd_priv`, `pciefd_rx_dma` for RX DMA records, `pciefd_page` for TX DMA pages, and `pciefd_tx_link` for chaining TX pages. The PCI ID table covers several PEAK PCIe FD form factors. Transport callbacks include `pciefd_pre_cmd`, `pciefd_write_cmd`, `pciefd_post_cmd`, `pciefd_enable_tx_path`, `pciefd_alloc_tx_msg`, and `pciefd_write_tx_msg`.

## Control flow
Board probe enables PCI, requests BARs, reads subsystem ID to determine channel count, maps BAR0, reads firmware version, applies a 32-bit DMA mask workaround for older firmware, stops the system clock, sets bus mastering, probes each CAN channel, resets and starts timestamp/system clocks, and stores driver data. Channel probe allocates the shared PEAK CAN FD netdevice, installs callbacks, maps channel registers, allocates coherent RX/TX DMA buffers, selects CAN clock, assigns IRQ, and registers the CAN device. On open, shared uCAN commands call `pciefd_pre_cmd()` to request IRQ, set RX DMA and IRQ thresholds, start RX, ACK the first tag, and enable IRQ; the RX barrier later enables TX DMA pages. IRQ reads the RX DMA status tag, feeds message lists to `peak_canfd_handle_msgs_list()`, processes TX link completions, wakes queues as appropriate, and ACKs the next RX DMA tag.

## Dependencies
This file depends on PCI, coherent DMA, CAN dev helpers, MMIO, interrupt handling, and the shared PEAK header. It assumes the hardware command port requires atomic 64-bit command writes protected by a board spinlock.

## Integration points
It links with `peak_canfd.c` in the `peak_pciefd` composite module. SocketCAN-facing behavior is mostly shared; this file provides the PCI board mechanics and DMA-backed message movement.

## Risks
RX IRQ ownership depends on a 4-bit tag stored in DMA memory; missed ACKs or tag mismatch can drop interrupts. TX pages are linked in a ring and require careful free-page accounting. Older firmware has a 64-bit DMA address workaround. The channel count is derived from subsystem ID thresholds, so unknown board variants may be misdetected.

## Test/build signals
Build requires PCI and the composite PEAK module. Runtime validation includes firmware/version probe logs, correct channel count, successful coherent DMA allocation, CAN netdevice registration per channel, IRQ delivery in MSI and shared INTA modes, TX page link completions, RX timestamped frames, and clean remove of all channels before BAR/PCI teardown.
