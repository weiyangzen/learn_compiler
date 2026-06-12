# Research: sources/linux/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dma.c

## Purpose
`intel-thc-dma.c` implements DMA buffer allocation, PRD programming, RXDMA reads, SWDMA read sequences, and TXDMA writes for the Intel Touch Host Controller. It converts Linux scatter-gather buffers into THC PRD tables and coordinates hardware DMA pointers with software-owned buffers.

## Important APIs/Data Structures
The exported API is `thc_dma_init()`, `thc_dma_set_max_packet_sizes()`, `thc_dma_allocate()`, `thc_dma_configure()`, `thc_dma_unconfigure()`, `thc_dma_release()`, `thc_rxdma_read()`, `thc_swdma_read()`, and `thc_dma_write()`. The key structures come from `intel-thc-dma.h`: `struct thc_dma_context`, per-channel `struct thc_dma_configuration`, `struct thc_prd_table`, and packed PRD entries. Helper functions manage PRD base registers, PRD control fields, read/write pointers, and SG-to-PRD copying.

## Control Flow
`thc_dma_init()` assigns each channel its direction, table count, and hardware register offsets. Callers set max packet sizes, which enable selected channels and align buffer sizes to 4 KiB. Allocation creates coherent PRD table memory and SG lists per PRD table, maps SG entries, and copies them into PRDs. Configuration resets DMA state, writes PRD base/control registers, and starts RXDMA2 by default.

RX reads inspect hardware read/write pointers, copy one completed PRD table into the caller buffer, refresh that PRD entry list, and advance the hardware-visible write pointer. SWDMA quiesces device interrupts, pauses normal RXDMA, temporarily disables I2C max-size/delay features, writes a short command into sequencing registers, starts SWDMA, waits for `swdma_done`, reads the SWDMA buffer, restores features, restarts RXDMA2, and unquiesces. TXDMA copies caller data into SG memory, updates PRD entries for the actual length, optionally quiesces when `perf_limit` is active, starts TXDMA, waits for `write_done`, then enforces the configured post-write delay.

## Dependencies
The file depends on DMA mapping, scatterlist, overflow helpers, delay functions, regmap, and THC register definitions from `intel-thc-hw.h`. It calls device helpers from `intel-thc-dev.c`, notably `thc_interrupt_quiesce()`, `thc_i2c_rx_max_size_enable()`, and `thc_i2c_rx_int_delay_enable()`.

## Integration Points
Interrupt completion is completed by `thc_interrupt_handler()` in `intel-thc-dev.c`, which sets `swdma_done` and `write_done`. Higher-level HID transport code uses RXDMA2 for normal input reports, TXDMA for output, and SWDMA for command-response reads. DMA configuration depends on max packet sizes selected by the transport.

## Risks
DMA buffer lifetime and mapping cleanup are critical; a partial allocation failure releases only earlier channels and relies on later teardown for full cleanup. Pointer wrap logic encodes THC-specific odd/even wrap values, so off-by-one changes can lose frames. SWDMA temporarily mutates I2C feature state and must restore it on all relevant paths. TXDMA completion cleanup only unquiesces in the error path when `restore_interrupts` is true; success relies on the expected interrupt/quiesce sequencing.

## Test/Build Signals
Build should catch structure layout and register mask mismatches. Runtime test signals include allocation failures, DMA stop timeouts, oversized messages, SG copy length mismatches, SWDMA completion timeout, and TXDMA active/timeout errors. Hardware tests should cover all enabled channel combinations, pointer wraparound, short and multi-page transfers, SWDMA while I2C Rx controls are enabled, and TX performance delay behavior.
