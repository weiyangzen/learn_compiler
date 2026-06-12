# Research: sources/linux/drivers/usb/musb/musb_dma.h

## Purpose
This header defines the generic DMA abstraction used by MUSB host and gadget paths. It lets platform-specific DMA engines present a common channel allocation, programming, abort, compatibility, and completion interface to the core.

## Important APIs and Data Structures
Important definitions include HSDMA register offsets, `DMA_ADDR_INVALID`, `is_dma_capable()`, DMA backend quirk helpers such as `musb_dma_cppi41()` and `musb_dma_inventra()`, `enum dma_channel_status`, `struct dma_channel`, and `struct dma_controller`. It declares `musb_dma_completion()` and the backend create/destroy APIs for Inventra, TUSB OMAP, CPPI41, and UX500 DMA.

## Control Flow
The header defines inline status behavior: if PIO-only is configured or the channel is `NULL`, `dma_channel_status()` reports unknown. In PIO-only builds, `musb_dma_controller_create()` and destroy are inline no-ops. Otherwise the core uses global function pointers set from platform ops to create and destroy the active DMA controller.

## Dependencies
The header depends on `struct musb_hw_ep`, `struct musb`, DMA address types, Kconfig symbols, and quirk bits defined in `musb_core.h`. Backend declarations depend on the corresponding DMA implementation objects being compiled when their Kconfig symbols are enabled.

## Integration Points
`musb_core.c` uses this abstraction for optional DMA setup and for `musb_dma_completion()`. Platform glue sets `dma_init` and `dma_exit` ops to one of the declared backend creators. `musb_cppi41.c` implements one backend using the `struct dma_controller` vtable.

## Risks
The abstraction uses global create/destroy function pointers in non-PIO builds, so only one active DMA scheme is expected. Channel status is protected by the controller lock by convention, not by type enforcement. Platform configurations that enable DMA but provide no ops fail probe. Backends must keep `actual_len`, `status`, and `rx_packet_done` coherent with endpoint handlers.

## Test and Build Signals
Build signals include PIO-only builds compiling with no backend and DMA builds resolving the selected backend symbols. Runtime signals include successful DMA controller creation when `use_dma` is true and a DMA mask exists, correct fallback to PIO when disabled, and endpoint handlers receiving completions through `musb_dma_completion()`.
