# Research: sources/linux/drivers/media/pci/tw686x/tw686x-regs.h

## Purpose
This header defines the TW686x MMIO register offsets, per-channel register-array helpers, DMA mode constants, status bits, and video standard encodings used by the TW686x core, video, and audio paths.

## Important APIs/Data Structures
The file is macro-only. `REG8_1`, `REG8_2`, and `REG8_8` generate eight-element register-offset arrays for per-channel DMA/controller registers. `VDREG8` maps decoder registers for eight video decoders with the chip's split register spacing, while `VDREG2` maps two decoder blocks. Key register names include `INT_STATUS`, `PB_STATUS`, `DMA_CMD`, `VIDEO_FIFO_STATUS`, `DMA_CHANNEL_ENABLE`, `VDMA_CHANNEL_CONFIG`, page-table address registers, and decoder controls such as `VIDSTAT`, `SDT`, `SDT_EN`, `VIDEO_FIELD_CTRL`, and scaler/crop registers.

## Control Flow
There is no executable control flow. Runtime code indexes these arrays by channel number to program DMA addresses, scatter-gather page tables, frame size, input routing, video standards, field decimation, and decoder controls. Status bits such as `INT_STATUS_DMA_TOUT`, `TW686X_VIDSTAT_HLOCK`, and `TW686X_VIDSTAT_VDLOSS` drive IRQ and input-status decisions.

## Dependencies
The macros assume Linux bit/size helpers such as `BIT`, `SZ_512`, and `SZ_4K` are available through including source headers. The register offsets are consumed through `reg_read()` and `reg_write()` wrappers in `tw686x.h`.

## Integration Points
`tw686x-core.c` uses global DMA and interrupt registers. `tw686x-video.c` uses channel arrays for DMA buffer addresses, SG page tables, video format programming, standards, controls, input status, and frame-rate field masks. The audio implementation uses the audio DMA size and audio control definitions declared here.

## Risks
Most definitions are raw hardware contracts, so incorrect offsets or channel array formulas would silently program wrong registers. The shared first-generation SG-table layout depends on `DMA_PAGE_TABLE*_ADDR` and `VDMA_CHANNEL_CONFIG` index semantics matching `tw686x-video.c`. `TW686X_FIFO_ERROR(x)` masks away the low signal-loss byte and treats upper FIFO status bits as error indicators.

## Test/Build Signals
Compilation validates macro syntax and available bit/size helpers. Runtime validation comes from successful probe, working V4L2 controls, standard detection, DMA buffer cycling, and correct input status reporting for lock and signal loss.
