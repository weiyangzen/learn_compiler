# Research: sources/linux/drivers/dma/ppc4xx/dma.h

## Purpose
`dma.h` defines PPC440SPe DMA-engine register layouts, command-descriptor formats, opcode constants, FIFO parameters, interrupt masks, and address-encoding helpers for the DMA0/DMA1 engines and shared I2O block.

## Important APIs and Data Structures
- `struct dma_cdb`: the hardware command descriptor block used by DMA0/DMA1, containing opcode, attributes, source/destination scatter-gather addresses, and byte count.
- `struct dma_regs`: MMIO register layout for a DMA engine, including command/status FIFO pointers, current descriptor registers, error/status fields, and FIFO sizing/configuration registers.
- `struct i2o_regs`: MMIO layout for the shared I2O block used to configure interrupt routing and FIFO memory base addresses.
- Constants such as `DMA_CDB_OPC_MV_SG1_SG2`, `DMA_CDB_OPC_MULTICAST`, `DMA_CDB_OPC_DCHECK128`, and cued-XOR region/multiplier encodings underpin the descriptor synthesis logic in `adma.c`.
- `DMA0_FIFO_SIZE`, `DMA1_FIFO_SIZE`, `DMA_CFG_*`, `I2O_IOPIM_*`, and `DMA_CDB_*` macros define the low-level programming model that the implementation writes directly into hardware.

## Control Flow
- This header itself is declarative, but it controls execution paths in the implementation by defining how CDB fields and register bits are interpreted.
- FIFO sizing constants determine coherent pool sizing and initial `fsiz` programming during probe and global setup.
- Opcode and cued-address macros determine whether a descriptor performs memcpy, multicast/WXOR, RXOR-assisted PQ, or zero-sum validation.
- Interrupt-mask constants control how `adma.c` unmasks DMA completion/error routing through the shared I2O block.

## Dependencies
- Depends only on `<linux/types.h>` for fixed-width integer types.
- Is consumed by `adma.h` and then by `adma.c`; no standalone logic references it directly.
- Has conditional compilation around `CONFIG_440SP`, which changes multiplier and region bit offsets for cued-XOR encodings.

## Integration Points
- Provides the binary contract between software-generated descriptors and PPC440SPe DMA hardware.
- Couples the ADMA driver to the SoC's I2O interrupt/fifo infrastructure through `struct i2o_regs` and associated masks.
- Exposes RXOR region encodings (`DMA_RXOR123`, `DMA_RXOR124`, `DMA_RXOR125`, `DMA_RXOR12`) used by higher-level RAID-6 path selection.

## Risks
- The register structs must match silicon documentation exactly; field drift or packing mistakes would corrupt MMIO accesses.
- `CONFIG_440SP` alters cued-XOR bit placement, so build-configuration mistakes can produce valid-looking but incorrect descriptors.
- Macros conflate transport concerns and RAID semantics in the same address fields, which increases the chance of subtle encoding bugs.

## Test and Build Signals
- Compile-time signal comes from successful inclusion in `adma.c`; many core driver branches depend on these constants being present and consistent.
- Runtime signal is implicit: probe programs `dma_regs->fsiz` and `dma_regs->cfg`, and submission writes `dma_cdb` instances to hardware FIFOs using this layout.
- No direct tests are defined here; hardware bring-up and completion/error IRQ behavior are the practical validation points.
