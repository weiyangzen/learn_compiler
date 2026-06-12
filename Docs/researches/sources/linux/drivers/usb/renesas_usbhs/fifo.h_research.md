# Research: sources/linux/drivers/usb/renesas_usbhs/fifo.h

## Purpose

This header declares the Renesas USBHS FIFO, DFIFO, and packet-transfer interfaces shared by FIFO implementation, pipe logic, host mode, and gadget mode.

## Important APIs/Data Structures

`struct usbhs_fifo` describes one FIFO port with data, selector, and control register offsets, current pipe, optional TX/RX DMA channels, and SH DMA slave IDs. `struct usbhs_fifo_info` groups one CFIFO and up to four DFIFOs. `struct usbhs_pkt` is the queued transfer unit, and `struct usbhs_pkt_handle` provides `prepare`, `try_run`, and `dma_done` state-machine hooks.

The header declares FIFO lifecycle helpers, packet queue helpers, and handler tables for PIO, DMA, DCP data/status stages, and control-stage completion.

## Control Flow

Consumers initialize packets with `usbhs_pkt_init()`, queue them with `usbhs_pkt_push()`, and start processing with `usbhs_pkt_start()`. The active handler table determines whether preparation enables PIO interrupts, starts DMA, or performs DCP control-stage sequencing. `usbhs_pkt_pop()` cancels or removes queued packets.

## Dependencies

It includes interrupt, SH DMA, workqueue, architecture DMA, and `pipe.h` definitions. The header is part of a circular internal interface: packets reference pipes, pipes reference handlers, and FIFO state references both.

## Integration Points

`mod_gadget.c` wraps `usb_request` objects in `struct usbhs_pkt`; `mod_host.c` wraps URBs in `struct usbhs_pkt`. `fifo.c` implements all declared APIs. `pipe.c` calls `usbhs_fifo_clear_dcp()` when clearing the DCP pipe.

## Risks

The packet abstraction exposes mutable fields used by multiple modules, so callers must honor FIFO locking and handler ownership rules. `USBHS_MAX_NUM_DFIFO` is fixed at four, but some SoCs may expose fewer usable DMA channels. DMA fields are present unconditionally, so build and runtime assumptions must match DMAengine availability.

## Test/Build Signals

Build validation is that all FIFO, pipe, host, and gadget files compile against the shared packet definitions. Runtime validation is indirect through successful queuing, cancellation, DMA fallback, DCP clearing, and interrupt-driven packet completion.
