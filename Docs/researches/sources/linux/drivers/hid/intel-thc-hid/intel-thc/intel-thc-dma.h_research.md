# Research: sources/linux/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dma.h

## Purpose
`intel-thc-dma.h` defines the Intel THC DMA programming model exposed to the rest of the THC driver stack. It captures hardware PRD layout, channel identifiers, DMA buffer geometry, and the public DMA helper API.

## Important APIs/Data Structures
`enum thc_dma_channel` names RXDMA1, RXDMA2, TXDMA, and SWDMA. `struct thc_prd_entry` is a bitfield representation of the hardware physical memory descriptor: shifted destination address, interrupt-on-completion bit, length, end-of-PRD marker, and hardware status. `struct thc_prd_table` groups `PRD_ENTRIES_NUM` entries. `struct thc_dma_configuration` stores per-channel PRD memory, SG lists, DMA direction, enabled state, PRD table count, max packet size, and register offsets/control values. `struct thc_dma_context` owns the four channel configurations plus write-interrupt and temporary I2C feature-state flags.

## Control Flow
Callers initialize context with `thc_dma_init()`, enable channels via `thc_dma_set_max_packet_sizes()`, allocate backing memory with `thc_dma_allocate()`, program hardware with `thc_dma_configure()`, and later unconfigure/release resources. Data movement occurs through `thc_rxdma_read()`, `thc_swdma_read()`, and `thc_dma_write()`.

## Dependencies
The header depends on Linux bit, DMA mapping, sizes, time, and type definitions. It forward-declares `struct thc_device` to avoid a full dependency on `intel-thc-dev.h`.

## Integration Points
This header is included by `intel-thc-dev.h` and `intel-thc-dma.c`. Its exported functions are used by THC transport drivers to move HID reports through hardware DMA engines. The context is embedded by pointer in `struct thc_device`, making it part of the controller lifetime.

## Risks
The PRD bitfield layout must match hardware and compiler expectations. Address shifting assumes 1 KiB alignment and 54-bit destination addresses. Constants such as `PRD_ENTRIES_NUM`, `PRD_TABLES_NUM`, pointer masks, and wrap values are consumed by pointer and buffer logic; changing them without hardware validation can corrupt DMA sequencing. The temporary feature flags in `struct thc_dma_context` are only valid during SWDMA operations.

## Test/Build Signals
Compile signals include successful bitfield use and DMA API inclusion across THC files. Runtime validation should verify PRD table sizes, SG list entry counts, 4 KiB alignment assumptions, RX/TX/SW channel enablement from max packet sizes, and correct wraparound across all PRD table slots.
