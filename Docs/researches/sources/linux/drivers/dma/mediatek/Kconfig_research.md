# Research: sources/linux/drivers/dma/mediatek/Kconfig

## Purpose
This Kconfig file defines the build-time configuration entries for the MediaTek DMA drivers in this directory: High-Speed DMA, Command-Queue DMA, and UART APDMA.

## Important APIs/data structures
- `config MTK_HSDMA`: tristate option for the HSDMA memcpy engine.
- `config MTK_CQDMA`: tristate option for the CQDMA memcpy engine.
- `config MTK_UART_APDMA`: tristate option for UART slave DMA support.
- Dependency/select metadata acts as the key interface here rather than C APIs.

## Control flow
- Kconfig evaluation exposes each option when its architecture or dependency predicates are satisfied.
- `MTK_HSDMA` and `MTK_CQDMA` are available for `ARCH_MEDIATEK || COMPILE_TEST`, enabling cross-build coverage outside MediaTek platforms.
- `MTK_UART_APDMA` requires `OF` and `SERIAL_8250_MT6577`, tying it directly to the MediaTek UART stack.
- Each option selects `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`; `MTK_CQDMA` additionally selects `ASYNC_TX_ENABLE_CHANNEL_SWITCH`.

## Dependencies
- Core Kconfig symbols: `DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`, `ASYNC_TX_ENABLE_CHANNEL_SWITCH`, `OF`, `SERIAL_8250_MT6577`, `ARCH_MEDIATEK`, and `COMPILE_TEST`.
- The help text indicates intended hardware usage: HSDMA and CQDMA for memory-to-memory offload, UART APDMA for UART DMA.

## Integration points
- Feeds the local `Makefile` so the corresponding object files are built when enabled.
- Establishes compile-time prerequisites that align with the driver implementations:
  - HSDMA and CQDMA rely on dmaengine plus virtual channels.
  - UART APDMA integrates with MediaTek 8250 UART support.
- `COMPILE_TEST` support makes HSDMA/CQDMA visible to broader CI even without MediaTek hardware.

## Risks
- `MTK_UART_APDMA` lacks `COMPILE_TEST`, so build coverage is narrower and tied to a UART driver selection.
- Help text states controller intent, but the real operational constraints live in the C files; Kconfig alone does not enforce runtime property requirements like `dma-requests` or channel resources.
- The CQDMA `ASYNC_TX_ENABLE_CHANNEL_SWITCH` select reflects async-tx integration, so disabling or changing async-tx behavior elsewhere could affect expectations.

## Test/build signals
- Build presence is controlled entirely by the three config symbols.
- `COMPILE_TEST` availability for HSDMA/CQDMA is a positive signal for automated build coverage.
- `MTK_UART_APDMA` buildability depends on serial support being enabled, which is a stronger integration signal with the UART subsystem than the other two entries.
