# Research: sources/linux/sound/soc/amd/acp/acp-platform.c

## Purpose
This file implements the generic ACP PCM component for I2S/PDM DMA buffer management. It provides PCM hardware constraints, stream allocation, DMA page-table programming, pointer reporting, and component registration for generation-specific ACP platform drivers.

## Important APIs/Data Structures
Exported APIs are `config_pte_for_stream()`, `config_acp_dma()`, `acp_platform_register()`, and `acp_platform_unregister()`. Internal component callbacks include `acp_dma_open()`, `acp_dma_hw_params()`, `acp_dma_pointer()`, `acp_dma_new()`, and `acp_dma_close()`. It uses `struct acp_stream` as the per-substream runtime object and `struct acp_chip_info` for MMIO/resources.

## Control Flow
Open allocates a stream, selects PCM hardware limits by ACP revision, applies DMA-size and period constraints, enables external interrupts, and appends the stream to `chip->stream_list`. hw_params configures the ATU/PTE registers and writes page-table entries for the DMA buffer. pointer reads ACP linear position counters via `acp_get_byte_count()`, wraps by buffer size, and converts bytes to frames. close removes the stream from the list and frees it.

## Dependencies
It depends on ASoC component APIs, PCM constraints, DMA buffer management, MMIO writes, and register/resource definitions from `amd.h` and `acp-mach.h`.

## Integration Points
Generation drivers call `acp_platform_register()` after assigning their DAI array to `chip->dai_driver`. Resume paths in generation drivers reuse `config_pte_for_stream()` and `config_acp_dma()` to restore active streams. PDM and I2S DAI ops rely on `runtime->private_data` being an `acp_stream`.

## Risks
Page-table offsets differ for ACP70+ and older revisions; wrong offsets corrupt DMA. The stream list is shared with resume paths and IRQ logic, so locking discipline matters. `acp_platform_register()` ignores the return value in some callers, which can hide component registration failures.

## Test/Build Signals
Build signals include successful export namespace resolution. Runtime signals include PCM open with expected hw constraints, successful buffer allocation, monotonic pointer updates, working suspend/resume stream restoration, and no invalid DAI ID messages from DMA setup.
