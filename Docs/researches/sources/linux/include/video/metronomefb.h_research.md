# Research: sources/linux/include/video/metronomefb.h

## Purpose
`metronomefb.h` defines command memory, framebuffer private state, and board callback contracts for the Metronome e-paper framebuffer driver.

## Important APIs/Data Structures
`struct metromem_cmd` is the controller command block with opcode, fixed argument area, and checksum. `struct metronomefb_par` stores command/waveform/image memory pointers, checksum table, DMA address, `fb_info`, board pointer, wait queue, frame count, extra memory size, and timing/data fields. `struct metronome_board` supplies board hooks for reset/standby, cleanup, event waiting, interrupt setup, framebuffer setup, IO setup, panel-type query, and board memory/geometry/waveform data.

## Control Flow
The generic driver initializes board IO and framebuffer memory through `setup_io()` and `setup_fb()`, configures IRQ/event handling through `setup_irq()` and wait hooks, fills Metronome command/image memory, waits for controller events, and uses reset/standby hooks during power sequencing. Cleanup delegates board-specific teardown through `cleanup()`.

## Dependencies
The structures refer to `u16`, `u8`, `dma_addr_t`, `struct fb_info`, `wait_queue_head_t`, and `struct module`. Including C files must provide the Linux type, framebuffer, waitqueue, DMA, and module declarations.

## Integration Points
Board implementations integrate through `struct metronome_board`. The framebuffer core integrates via `fb_info`, DMA-backed controller memory, waveform/image buffers, and host LCD `fb_info` when the board uses a host controller.

## Risks
The command argument array size is derived from a 64-byte command block and depends on `u16` width. DMA memory, command checksums, and waveform sizes must agree with board firmware or display updates can fail silently. Event wait hooks can be interrupt-based or polling-like; wrong semantics can deadlock update flow.

## Test/Build Signals
Build signals include metronomefb and board files compiling with the callback signatures. Runtime signals include successful IO/framebuffer setup, valid panel type detection, command checksum acceptance, event wakeups, and clean reset/standby transitions.
