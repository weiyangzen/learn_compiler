# Research: sources/linux/drivers/net/wan/wanxlfw.S

## Purpose
`wanxlfw.S` is the wanXL card firmware source. It runs on the card processor, initializes interrupts and SCC HDLC channels, handles host doorbells, moves packet data between PCI and onboard buffers, reports RX/TX/cable events to the host, and maintains shared descriptor/status state.

## Important APIs/data structures
The firmware consumes constants from `wanxl.h`, including doorbells, packet states, descriptor sizes, buffer counts, status offsets, and HDLC settings. It defines hardware register addresses for PCI9060, QUICC/CPM, SCC parameter RAM/registers, PLX DMA, CSR cable registers, and dual-port RAM. Runtime variables track `channel_stats`, per-port TX/RX indices/counts, parity bytes, and CSR output state.

## Control flow
Firmware `_start` jumps to `init`, which prepares shared PCI addresses, installs interrupt vectors, configures CPM/timer/PLX DMA interrupts, optionally tests RAM, reports init completion, and initializes cable status. The main loop waits for accumulated doorbell/SCC events, then per port handles close, open, TX queueing, SCC TX completion, and RX processing before ringing host doorbells. `open_port` configures clocking, DTR, TX/RX buffer descriptors, SCC parity/CRC and encoding, and enables SCC interrupts. `tx` copies host TX descriptors into onboard buffers and marks SCC BDs ready. `rx` validates SCC RX buffer status, strips CRC length, copies data to host RX descriptors, and reports RX doorbells. `tx_end` marks host TX descriptors sent or underrun. Interrupt handlers collect PLX doorbells, DMA completions, SCC events, and timer-driven cable status checks.

## Dependencies
The firmware depends on the wanXL shared header, Linux HDLC ioctl constants, m68k assembly syntax, PLX9060 DMA/doorbell registers, QUICC CPM/SCC hardware, and the build step that emits `wanxlfw.inc` for the host driver.

## Integration points
The host driver copies the assembled firmware into onboard memory, writes shared status addresses into the firmware parameter area, and jumps into it through PUTS mailboxes. Host and firmware exchange work through shared `desc_t`/`port_status_t` structures and PLX doorbells.

## Risks
Assembly-level descriptor ownership, DMA copy completion waits, and interrupt masking are fragile. Host/firmware ABI mismatches from `wanxl.h` changes can break packet movement. Error handling is minimal for unexpected hardware states. Optional RAM detection changes mailbox semantics and must match host expectations.

## Test/build signals
Signals include successful firmware assembly/include generation, host mailbox init completion, open/close acknowledgement through `STATUS_OPEN`, RX/TX doorbells, cable status updates, and correct CRC/encoding behavior for all supported parity modes.
