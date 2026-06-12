# Research: sources/linux/drivers/dma/st_fdma.h

## Purpose
This header defines the private ABI for the ST FDMA driver: hardware node format, request-control bit encodings, per-channel/per-device state, and register-access macros for both peripheral MMIO and the FDMA DMEM windows exported by the slim remote processor.

## Important APIs/Data Structures
- `struct st_fdma_hw_node` is the hardware descriptor format consumed by FDMA firmware/hardware. It contains next-pointer, control, byte count, source/destination addresses, and a `struct st_fdma_generic_node` payload; the whole node is 32-byte aligned.
- `struct st_fdma_sw_node` pairs one hardware node pointer with its DMA address for software queueing.
- `struct st_fdma_desc` is the software transaction object used by `st_fdma.c`: `virt_dma_desc`, back-pointer to channel, cyclic flag, node count, and a flexible array of `st_fdma_sw_node`.
- `struct st_fdma_cfg` carries per-client request configuration: OF node, transfer type (`FREE_RUN` or `PACED`), device address, direction, request line, and request-control bits.
- `struct st_fdma_chan` stores one channel’s runtime state including the node DMA pool, cached slave config, cached request config, allocated DREQ line, `virt_dma_chan`, current descriptor, and status.
- `struct st_fdma_dev` stores controller-global state: device pointer, SoC driver data, DMAengine device, slim remoteproc handle, IRQ, channel array, shared DREQ bitmap, channel count, and firmware name buffer.
- The header also defines the FDMA command/int register offsets, DMEM access macros (`fchan_read`, `fnode_write`, `dreq_write`), and node/request-control bitfields.

## Control Flow
- There is no executable logic here, but the structures and macros define the control model used in `st_fdma.c`: channels are started by writing node pointers/counts into DMEM, request lines are configured through `dreq_write`, and interrupt/command state is inspected through the accessor macros defined here.
- The layout of `st_fdma_hw_node` and the request-control bit definitions determine how memcpy, slave, and cyclic preparation routines serialize work for firmware consumption.

## Dependencies
- DMAengine, DMA pool, MMIO, and slim remoteproc headers.
- `virt-dma.h` for the embedded `virt_dma_desc` / `virt_dma_chan` types.
- Generic kernel bit macros (`BIT`, `GENMASK`) assumed by the register definitions.

## Integration Points
- Included exclusively by `st_fdma.c` in this subset, but it also codifies the contract with the slim remoteproc memory layout through the accessor macros.
- The request-control mask `FDMA_REQ_CTRL_CFG_MASK` shapes what DT clients may safely pass in the OF DMA phandle arguments.
- `FDMA_DMA_BUSWIDTHS` in the companion C file is consistent with the width-related control fields defined here.

## Risks
- The DMEM accessor macros depend on the exact memory-map contract of `st_slim_rproc`; any firmware-side layout change would invalidate these offsets.
- The header reserves DREQ namespace width and firmware-name size with compile-time constants, so mismatches against future firmware/controller variants would require synchronized updates.
- Because node and command formats are encoded entirely in macros, incorrect bit definitions here would corrupt every transfer type without localized failure.

## Test/Build Signals
- This header has no standalone runtime behavior; its quality signal is successful compilation plus correct descriptor/register behavior in `st_fdma.c`.
- The strong use of named bitfield macros and packed/aligned structs indicates it is intended as a strict hardware contract rather than a convenience wrapper.
