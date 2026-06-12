# Research: sources/linux/drivers/net/wireless/ath/ath10k/ce.h

## Purpose
This header defines ath10k Copy Engine (CE) descriptor formats, ring and pipe state, bus operations, CE APIs, interrupt helpers, configuration structures shared with firmware, and service-to-pipe mapping structures.

## Important APIs/Data Structures
- `struct ce_desc` and `struct ce_desc_64` describe 32-bit and 64-bit CE descriptors.
- `struct ath10k_ce_ring` tracks ring size, software/write/hardware indices, DMA-coherent descriptor memory, optional shadow descriptors, and per-transfer contexts.
- `struct ath10k_ce_pipe` represents one CE pipe with callbacks, attributes, rings, register base, max source size, and selected ops.
- `struct ath10k_bus_ops` abstracts CE register reads/writes and bank count for PCI/AHB-style buses.
- `struct ath10k_ce` stores the global CE lock, bus ops, CE pipe array, and optional DDR read-index memory.
- Public APIs cover send, receive buffer posting, completion polling, cancellation/revocation, pipe allocation/init/free, interrupt enable/disable/service, register dumping, and RRI allocation.
- `struct ce_attr`, `struct ath10k_ce_ops`, `struct ce_pipe_config`, and `struct ce_service_to_pipe` define pipe attributes, implementation variants, firmware pipe config, and service mapping.

## Control Flow
There is no executable flow in this header. Callers allocate CE pipes with attributes, initialize hardware rings, post destination buffers, queue source buffers, service interrupts or polling, drain completions, and free rings during shutdown.

## Dependencies
- Includes `hif.h` and depends on ath10k core hardware register maps, CE counts, target constants, DMA APIs, spinlocks, and endian helpers.
- CE operation selection and register helpers are implemented in `ce.c`.
- Bus-specific code supplies `ath10k_bus_ops`.

## Integration Points
- Used by ath10k PCI/AHB/SNOC-style transport and core HTC/HTT paths.
- BMI transports use CE numbers `BMI_CE_NUM_TO_TARG` and `BMI_CE_NUM_TO_HOST` from BMI definitions alongside CE APIs.
- Firmware startup consumes `struct ce_pipe_config` and `struct ce_service_to_pipe`.

## Risks
- Ring arithmetic assumes power-of-two ring sizes and one reserved slot to distinguish full from empty.
- Descriptor formats differ by target generation; selecting the wrong `ath10k_ce_ops` corrupts DMA addresses.
- `CE_DESC_FLAGS_META_DATA_MASK` and related macros depend on `ar`, so callers must use them in the expected lexical context.
- Interrupt and polling attributes must match hardware/firmware expectations or completions can be lost.

## Test/Build Signals
- Build with `CONFIG_ATH10K_CE` and transports using CE.
- Runtime signals include successful CE pipe allocation/init, firmware boot over BMI, TX/RX copy completions, interrupt summary servicing, clean shutdown drain, and useful CE register dumps on crash.
