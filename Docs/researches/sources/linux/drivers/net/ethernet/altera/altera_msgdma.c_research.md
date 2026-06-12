# Research: sources/linux/drivers/net/ethernet/altera/altera_msgdma.c

## Purpose
`altera_msgdma.c` implements the modular SGDMA backend for the Altera Triple-Speed Ethernet driver. It programs mSGDMA descriptor, CSR, and response registers for TX, RX, reset, interrupt masking, and completion/status reporting.

## Important APIs and Data Structures
The file implements the function set declared in `altera_msgdma.h`: `msgdma_initialize()`, `msgdma_uninitialize()`, `msgdma_start_rxdma()`, `msgdma_reset()`, IRQ enable/disable/clear helpers, `msgdma_tx_buffer()`, `msgdma_tx_completions()`, `msgdma_add_rx_desc()`, and `msgdma_rx_status()`.

It uses `struct altera_tse_private` and `struct tse_buffer` from the main TSE driver, plus `struct msgdma_extended_desc`, `struct msgdma_csr`, and `struct msgdma_response` offset macros from `altera_msgdmahw.h`.

## Control Flow
Initialization and uninitialization are no-ops for mSGDMA because descriptors are written directly to hardware FIFO/register windows. Reset clears RX status, asserts RX reset, polls the resetting bit with a watchdog loop, clears status, then repeats the same sequence for TX.

TX flow writes a single extended descriptor to the TX descriptor port: read address from the skb DMA buffer, zero write address, packet length, stride, and `MSGDMA_DESC_CTL_TX_SINGLE`. The function returns zero to indicate completion is pending.

TX completion flow reads the TX CSR read/write fill level. If descriptors remain in use, it derives ready completions from producer/consumer counters and FIFO in-use count. If the FIFO is empty, it checks the busy bit to account for a buffered final packet.

RX flow writes a descriptor to the RX descriptor port using the buffer DMA address as the write address, buffer size as length, and control bits for end-on-EOP/end-on-length plus completion, early, error IRQ, and go. RX status reads the response FIFO when non-empty and returns status in the upper 16 bits and byte count in the lower 16 bits.

## Dependencies
The file depends on `altera_utils.h` MMIO helpers (`csrwr32`, `csrrd32`, bit helpers), `altera_tse.h` private state, netdevice warnings, udelay polling, and the mSGDMA hardware header.

## Integration Points
The main Altera TSE driver can select this backend through a DMA ops table outside this subset. It supplies CSR, descriptor, and response MMIO bases through `struct altera_tse_private`, and it owns TX/RX producer/consumer counters and buffers.

## Risks
The reset loops rely on `ALTERA_TSE_SW_RESET_WATCHDOG_CNTR`; if hardware never clears reset, the driver logs a warning and continues after clearing status. Completion math depends on main-driver producer/consumer counters being synchronized with descriptor submission. RX status returns zero when no response is present, so callers must distinguish no packet from status-zero edge cases according to the main driver's contract.

## Test and Build Signals
Build signals include successful compilation into `altera_tse.o`. Runtime signals include reset warnings absent, interrupts toggling through global interrupt bits, TX descriptors leaving the FIFO, completion counts matching transmitted buffers, RX response FIFO producing length/status values, and no DMA buffer leaks in main-driver RX recycling.
