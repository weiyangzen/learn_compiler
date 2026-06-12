# Research: sources/linux/sound/soc/intel/avs/cldma.c

## Purpose
Implements the HDA code-loader DMA engine used by older AVS platforms to transfer firmware and modules into DSP memory.

## Important APIs/data structures
Key data is private `struct hda_cldma`, the global `code_loader`, stream-register macros, the delayed copy worker, and public APIs `hda_cldma_init/free()`, `setup()`, `reset()`, `start()/stop()`, `set_data()`, `transfer()`, `fill()`, and `interrupt()`.

## Control flow
Initialization allocates data and BDL DMA buffers and records DSP stream register base. Setup builds BDLEs, writes BDL/CBL/LVI/stream-tag registers, and enables SPIB. Transfer seeds the circular buffer, then delayed work starts DMA and waits for interrupt completions; on each IOC it refills until all bytes are transferred. Interrupt handling disables CLDMA interrupts, records SD status, and completes the waiter.

## Dependencies
Depends on HD-audio stream register helpers, SG DMA allocation, delayed work/completions, and AVS ADSP interrupt registers from `registers.h`.

## Integration points
Used by `loader.c` for CLDMA base firmware, library, and module transfer. The DSP interrupt path must call `hda_cldma_interrupt()` for CLDMA status to wake the worker on CLDMA-capable platforms.

## Risks
Timeouts, missing interrupts, wrong BDL construction, or SPIB pointer errors can hang firmware load. `code_loader` is global, so concurrent transfers must be serialized by higher-level firmware/module loading paths.

## Test/build signals
Build signal is inclusion with the AVS core. Runtime signals are CLDMA reset/start/IOC timeout logs and successful firmware-ready completion during CLDMA boot.
