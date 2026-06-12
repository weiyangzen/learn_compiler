# Research: sources/linux/arch/powerpc/include/asm/async_tx.h

## Purpose
Architecture hook for choosing async DMA engines on PowerPC. It optionally overrides the generic channel-selection logic for IBM 440SPe/440SP systems.

## Important APIs/Data Structures
When `CONFIG_440SPe` or `CONFIG_440SP` is set, the important API is `ppc440spe_async_tx_find_best_channel()` and the `async_tx_find_channel(...)` macro redirects there. Otherwise the macro falls back to `__async_tx_find_channel(struct async_submit_ctl *, enum dma_transaction_type)`.

## Control Flow
Compile-time config chooses whether async-tx users get PowerPC-specific channel selection or the generic helper. At runtime the selected function chooses a DMA channel based on operation type and participating page lists.

## Dependencies
Depends on the async_tx and DMAEngine core types, plus an SoC-specific implementation on 440SP-class systems. On other systems it depends only on the generic async-tx helper.

## Integration Points
Integrated by RAID/xor/memcpy async offload users that include the architecture async-tx hook. The file customizes the architecture-to-DMAEngine boundary without altering generic call sites.

## Risks
Macro redirection means signature mismatches or stale callers can be hard to diagnose. The 440SP-specific path also carries platform coupling that generic test coverage may not exercise often.

## Test/Build Signals
Build signals are successful compilation under both 440SP and non-440SP configs. Runtime signals come from DMA offload paths selecting channels successfully and falling back cleanly when hardware support is absent.
