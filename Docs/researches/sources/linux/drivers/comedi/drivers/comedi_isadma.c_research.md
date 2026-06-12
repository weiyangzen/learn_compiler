# Research: sources/linux/drivers/comedi/drivers/comedi_isadma.c

## Purpose
`comedi_isadma.c` is a generic helper module for ISA DMA management in Comedi drivers. It abstracts channel allocation, coherent buffer allocation, programming, polling, residue handling, and teardown for one- or two-buffer DMA schemes.

## Important APIs/data structures
- `struct comedi_isadma` and `struct comedi_isadma_desc` from `comedi_isadma.h`.
- Exported operations: `comedi_isadma_program()`, `comedi_isadma_disable()`, `comedi_isadma_disable_on_sample()`, `comedi_isadma_poll()`, `comedi_isadma_set_mode()`, `comedi_isadma_alloc()`, `comedi_isadma_free()`.
- `comedi_isadma_alloc()` is the key constructor: it allocates descriptor storage, requests DMA channels, allocates coherent buffers, and assigns transfer direction.

## Control flow
- Callers allocate DMA state with `comedi_isadma_alloc()`, passing the number of descriptors, DMA channels, buffer size, and direction. The function chooses the device used for DMA mapping, coerces a 24-bit DMA mask if needed, requests DMA channels, allocates coherent buffers for each descriptor, and sets each descriptor’s mode.
- `comedi_isadma_program()` acquires the ISA DMA lock, clears the flip-flop, writes transfer mode/address/count, and enables the DMA channel.
- `comedi_isadma_disable()` disables a channel under the DMA lock and returns the residual byte count.
- `comedi_isadma_disable_on_sample()` repeatedly re-enables/disables DMA if the residue ends in a partial sample, trying to stop on a sample boundary while detecting stalls.
- `comedi_isadma_poll()` reads the residue counter, compensates for rollover and `isa_dma_bridge_buggy`, and converts residue into a current byte position within the active buffer.
- `comedi_isadma_free()` frees coherent buffers, releases any second DMA channel, releases the primary channel, and deallocates the wrapper object.

## Dependencies
- Linux ISA DMA APIs (`claim_dma_lock`, `set_dma_mode`, `set_dma_addr`, `get_dma_residue`, `request_dma`, `free_dma`).
- Coherent DMA allocation APIs and Comedi device metadata (`dev->hw_dev`, `dev->class_dev`, `dev->board_name`).
- Core Comedi declarations from `comedidev.h`.

## Integration points
- Intended for reuse by ISA Comedi board drivers that need consistent DMA setup and teardown.
- The helper is bus-agnostic at the Comedi-driver layer; integrating drivers decide when to switch descriptors, call `program`, poll progress, or stop transfers.
- Exported symbols make it a shared support library rather than a standalone driver.

## Risks
- ISA DMA is inherently legacy and platform-sensitive; `isa_dma_bridge_buggy` handling shows that some environments need special counter-read behavior.
- `comedi_isadma_disable_on_sample()` uses a bounded retry loop with microsecond delays; if hardware behaves unexpectedly, residue may still stop off-sample.
- Correct operation depends on callers using an accurate sample size and consistent buffer/descriptor ownership rules.

## Test/build signals
- The file is a pure helper module with all major entry points exported using `EXPORT_SYMBOL_GPL`.
- There are no in-file tests; validation comes from ISA board drivers successfully allocating channels, transferring data, and polling residue.
- The code includes explicit fallback/error cleanup through `comedi_isadma_free()`, which is a positive signal for integration robustness.
