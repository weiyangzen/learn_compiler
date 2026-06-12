# Research: sources/linux/drivers/usb/renesas_usbhs/fifo.c

## Purpose

This file implements the Renesas USBHS FIFO and packet-transfer engine. It queues `usbhs_pkt` objects on pipes, selects CFIFO/DFIFO ports, performs PIO transfers, chooses DMA when possible, handles DMA completion, and wires BRDY/BEMP interrupts to packet handlers.

## Important APIs/Data Structures

Public in-driver APIs include `usbhs_pkt_init()`, `usbhs_pkt_push()`, `usbhs_pkt_pop()`, `usbhs_pkt_start()`, `__usbhsf_pkt_get()`, `usbhs_fifo_init()`, `usbhs_fifo_quit()`, `usbhs_fifo_probe()`, `usbhs_fifo_remove()`, and `usbhs_fifo_clear_dcp()`. It exports packet handler tables declared in `fifo.h`, including PIO push/pop, DMA push/pop, control-stage, and DCP data/status handlers.

The key runtime objects are `struct usbhs_fifo`, `struct usbhs_pkt`, and `struct usbhs_pkt_handle`. A packet carries buffer, length, actual count, zero-packet request, DATA0/1 sequence, selected handler, DMA address/result, and completion callback.

## Control Flow

`usbhs_pkt_push()` appends a packet to a pipe queue under the driver spinlock and snapshots the pipe's current handler. `usbhs_pkt_start()` invokes the packet's `prepare` method. Interrupts invoke `try_run` through `usbhsf_irq_empty()` or `usbhsf_irq_ready()`, and DMA completion invokes `dma_done()` through `usbhsf_dma_complete()`. When a handler marks a packet done, it is removed from the queue, its callback is called outside the lock, and the next packet is started.

PIO push selects CFIFO for write, writes up to maxpacket with 32-bit and byte accesses, updates actual length, handles short/zero packets, enables TX interrupts when more work remains, and enables the pipe. PIO pop prepares receive state, reads CFIFO data on BRDY, handles short packets and zero-length packets, and disables IRQ/running state when complete.

DMA handlers fall back to PIO for DCP, isochronous, short, unaligned, or unavailable FIFO cases. DMA setup maps buffers through the pipe module callback, selects an idle DFIFO, submits a slave transfer, enables DREQ, and completes by unmapping, stopping DREQ, unselecting FIFO, updating actual length, and possibly falling back to PIO for remainders.

## Dependencies

The file depends on common register helpers, pipe APIs, DMAengine, SH DMA slave metadata, workqueues, scatterlist definitions, IO accessors, and USBHS driver parameters such as `pio_dma_border`, `has_usb_dmac`, `cfifo_byte_addr`, and DMA slave IDs.

## Integration Points

`mod_gadget.c` and `mod_host.c` set `pipe->handler` before queuing requests. `pipe.c` provides pipe accessibility, enable/disable, sequence, maxpacket, FIFO selection, and BFRE helpers. `mod.c` consumes `mod->irq_empty`, `mod->irq_ready`, `irq_bempsts`, and `irq_brdysts` configured by `usbhs_fifo_init()`.

## Risks

PIO and DMA paths share pipe/FIFO state under a spinlock, while some DMA setup is deferred to workqueue for non-USB-DMAC paths; ordering around cancellation and completion is delicate. The code falls back from DMA to PIO in many cases, so handler mutation must preserve packet state. FIFO selection can fail when either the pipe or FIFO is busy. DCP direction switching and control status stages have special sequencing rules. DMA residue handling for USB-DMAC receive depends on FIFO length and transfer-size alignment.

## Test/Build Signals

Build coverage requires DMAengine and Renesas USBHS common/pipe headers. Runtime signals include successful CFIFO/DFIFO initialization, optional DMA channel discovery logs, correct BRDY/BEMP interrupt enable masks, request completion callbacks, no "fifo select error" or "null handler" messages, and successful PIO fallback when DMA constraints are not met. Tests should cover IN/OUT, DCP control stages, zero-length packets, short packets, DMA-aligned bulk transfers, DMA fallback, dequeue/cancel, and removal with active transfers.
