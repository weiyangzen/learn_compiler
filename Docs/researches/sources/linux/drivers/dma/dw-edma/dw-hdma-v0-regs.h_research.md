# Research: sources/linux/drivers/dma/dw-edma/dw-hdma-v0-regs.h

## Purpose
- Defines the native HDMA v0 register layout, interrupt/control bits, and linked-list descriptor formats used by the HDMA backend.
- Supplies the hardware-facing private ABI for channel MMIO and LL memory programming.

## Important APIs/Data Structures
- Bit definitions such as `HDMA_V0_CH_EN`, `HDMA_V0_STOP_INT_MASK`, `HDMA_V0_ABORT_INT_MASK`, `HDMA_V0_LINKLIST_EN`, and `HDMA_V0_DOORBELL_START` drive backend control flow.
- `struct dw_hdma_v0_ch_regs`, `struct dw_hdma_v0_ch`, and `struct dw_hdma_v0_regs` describe the per-channel and controller register map.
- `struct dw_hdma_v0_lli` and `struct dw_hdma_v0_llp` define the memory layout for HDMA LL entries and continuation pointers.

## Control Flow
- Declarative only, but the layout here directly determines how `dw-hdma-v0-core.c` configures direct and linked-list transfers, interrupt setup, MSI addresses, and doorbell operations.
- The separation of write and read channel register blocks inside `struct dw_hdma_v0_ch` is the core structural assumption behind the backend’s per-direction accessors.

## Dependencies
- Depends on generic DMA Engine type headers and bit macros used by the backend.
- Assumes the HDMA v0 register semantics documented by the hardware design.

## Integration Points
- Shared by the HDMA backend execution code and its debugfs register dumper.
- The correctness of common-core transfer execution on HDMA-native devices depends on these offsets and packed descriptor layouts.

## Risks
- As with other hardware register headers, a compile-clean constant error here would translate directly into broken MMIO or LL programming.
- Packed LL and LLP structs are DMA-consumed formats, so field layout stability is mandatory.

## Test/Build Signals
- Strongest signal is successful HDMA transfer execution and correct interrupt decoding at runtime.
- Debugfs register reads offer a practical way to validate that offsets remain coherent with live hardware state.
