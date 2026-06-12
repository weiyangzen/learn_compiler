# Research: sources/linux/sound/pci/asihpi/hpios.c

## Purpose

`hpios.c` implements the Linux kernel OS abstraction functions needed by the AudioScience HPI driver. In this subset it supplies delay behavior and coherent DMA memory allocation/freeing.

## Important APIs and Data Structures

The exported functions are `hpios_delay_micro_seconds()`, `hpios_locked_mem_alloc()`, and `hpios_locked_mem_free()`. They operate on `struct consistent_dma_area`, which records a device pointer, allocation size, virtual address, and DMA handle.

## Control Flow

`hpios_delay_micro_seconds()` chooses `schedule_timeout_uninterruptible()` for longer delays when not in interrupt context, `udelay()` for delays up to 2000 microseconds, and `mdelay()` for longer atomic delays. `hpios_locked_mem_alloc()` calls `dma_alloc_coherent()` against the PCI device, fills the DMA area metadata on success, and returns HPI-style `0` for success or `1` for failure. `hpios_locked_mem_free()` releases coherent memory only when `size` is nonzero and clears the size field afterward.

## Dependencies

The implementation depends on HPI internals and debug logging, Linux delay/scheduler APIs, PCI devices, and coherent DMA mapping APIs.

## Integration Points

Hardware-specific HPI adapter code uses these functions for bus-master DMA buffers and timing waits. The inline accessors and structure definition live in `hpios.h`, while adapter probe supplies the PCI device used for coherent allocation.

## Risks

Delay selection is context-sensitive; scheduling in interrupt context would be invalid, while long `mdelay()` calls can stall the CPU. DMA handles are truncated to `u32` by the header accessor, so the larger driver must ensure 32-bit-addressable DMA expectations. Freeing an uninitialized or already-freed area returns failure but does not clear stale virtual or DMA addresses.

## Test and Build Signals

Build signals include coherent DMA API availability and matching `struct consistent_dma_area` declarations. Runtime signals include successful DMA allocation/free under supported PCI devices, no sleep-in-atomic warnings, and HPI hardware paths receiving valid coherent addresses.
