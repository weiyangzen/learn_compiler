# Research: sources/linux/drivers/media/pci/pt3/pt3.h

## Purpose
This header defines the shared PT3 driver contract across board, DMA, and I2C implementation files. It contains register offsets, buffer geometry, DMA descriptor layouts, board/adapter structures, frontend configuration structure, and cross-file prototypes.

## Important APIs/Data Structures
- Register constants such as `REG_VERSION`, `REG_I2C_W`, `REG_I2C_R`, and DMA offsets under `REG_DMA_BASE`.
- `struct pt3_i2cbuf` holds translated I2C command nibbles.
- DMA constants define TS packet size, transfer size, buffer counts, and descriptor page layout.
- `struct xfer_desc`, `struct xfer_desc_buffer`, and `struct dma_data_buffer` model hardware DMA rings.
- `struct pt3_adapter` and `struct pt3_board` are the central per-frontend and per-card state objects.

## Control Flow
The header has no runtime flow. Its prototypes describe the module's internal control boundaries: `pt3.c` drives lifecycle, `pt3_i2c.c` supplies the adapter algorithm and ROM init commands, and `pt3_dma.c` supplies buffer allocation and DMA processing.

## Dependencies
It depends on DVB demux/frontend/dmxdev headers and frontend/tuner configuration headers for TC90522, MXL301RF, and QM1D1C0042.

## Integration Points
All listed PT3 C files include this header. `pt3.c` uses the structures directly for board and adapter allocation; `pt3_dma.c` consumes DMA fields; `pt3_i2c.c` consumes `pt3_board`, `pt3_i2cbuf`, and register constants.

## Risks
Buffer sizing comments encode hardware requirements, such as no DMA transfer crossing 4 GiB and total buffer sizes aligning to TS packets. Changing constants can break descriptor construction or demux packet boundaries. Structure fields also encode ownership expectations across files, especially DMA buffer lifecycle and frontend cleanup.

## Test/Build Signals
Compile/link success across `pt3.o`, `pt3_i2c.o`, and `pt3_dma.o` validates prototypes. Runtime DMA and I2C behavior depends on register offsets and descriptor layouts matching the FPGA.
