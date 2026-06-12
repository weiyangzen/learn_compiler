# Research: sources/linux/drivers/soc/ti/knav_dma.c

## Purpose
Implements the TI Keystone Navigator packet DMA provider, exposing exclusive TX channel and RX flow handles to clients while programming packet DMA global, channel, scheduler, and flow registers from device tree topology.

## Important APIs/Data Structures
Exported APIs are `knav_dma_device_ready`, `knav_dma_open_channel`, and `knav_dma_close_channel`. Core structures include `struct knav_dma_pool_device`, `struct knav_dma_device`, `struct knav_dma_chan`, register layouts `reg_global`, `reg_chan`, `reg_tx_sched`, `reg_rx_flow`, and client configuration `struct knav_dma_cfg`.

## Control Flow
Probe creates a global pool device, enables runtime PM, iterates child DMA instances, maps register blocks, computes channel/flow counts from resource sizes, creates TX and RX channel records, and optionally enables all hardware. `knav_dma_open_channel` resolves a named client DMA channel through `ti,navigator-dmas` and `ti,navigator-dma-names`, verifies direction/config sharing, initializes hardware on first DMA use, and starts the channel on first channel use. Close decrements channel and DMA reference counts, tears down flows/channels when the last user exits, and powers down hardware state.

## Dependencies
Depends on OF DMA-style phandle arguments, platform MMIO resources, runtime PM, debugfs/seq_file, spinlocks, atomics, DMA direction definitions, and `linux/soc/ti/knav_dma.h`.

## Integration Points
Network and packet clients use the exported open/close APIs to bind queue-manager descriptors to packet DMA channels. Debugfs exposes active channel configuration through `knav_dma`. The driver expects a navigator cloud parent with `ti,navigator-cloud-address` and child DMA instance nodes.

## Risks
The driver uses a single global `kdev`, so multiple platform instances are not isolated. Channel sharing is allowed only for byte-identical configs, and mismatches fail late at open time. Teardown polling has a very short timeout, and flow starvation/FDQ detach ordering is critical for RX correctness.

## Test/Build Signals
Build with Keystone Navigator DMA and its public header enabled. Runtime checks include successful `DMA %s registered...` probe logs, `knav_dma_device_ready()` becoming true, debugfs `knav_dma` contents for active users, successful client open/close cycles, and no teardown timeout messages under packet traffic.
