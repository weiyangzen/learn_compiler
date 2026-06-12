# Research: sources/linux/drivers/crypto/marvell/cesa/cesa.h

## Purpose
This header defines the Marvell CESA hardware register map, SRAM layout, DMA/TDMA descriptors, engine/device/request data structures, helper inlines, and exported algorithm declarations used across the CESA driver.

## Important APIs / Data Structures
- Register and bitfield macros describe TDMA, accelerator, interrupt, and SRAM descriptor layout.
- Core runtime structs include `mv_cesa_dev`, `mv_cesa_engine`, `mv_cesa_req`, `mv_cesa_tdma_desc`, `mv_cesa_op_ctx`, and request-specific skcipher/ahash wrappers.
- Inline helpers manage operation descriptors, interrupt masks, request-type detection, engine selection, SG iteration, and SRAM copy wrappers.
- Function declarations expose queueing, TDMA manipulation, and algorithm objects from companion source files.

## Control Flow
As a header, it does not own execution flow, but it encodes the contracts that shape it: requests are either standard or DMA-backed depending on whether their chain is populated, engines are selected by lowest `load`, and TDMA iterators split large operations into SRAM-sized chunks.

## Dependencies
- Crypto internal skcipher and hash headers.
- DMA-pool and scatter-gather support from the kernel.

## Integration Points
- Shared by `cesa.c`, `cipher.c`, `hash.c`, and `tdma.c`.
- Provides the low-level hardware contract that the platform core and algorithm implementations both rely on.

## Risks
- Register macros and descriptor layout must exactly match hardware documentation; errors here corrupt every higher-level path.
- The global `cesa_dev` assumption is embedded in helper macros like `CESA_SA_SRAM_PAYLOAD_SIZE` and engine-selection logic.

## Test / Build Signals
- Mostly compile-time, but runtime failures in interrupts, TDMA chains, or SRAM offsets often trace back to this header’s definitions.
- The breadth of declarations makes missing-prototype or structure-layout regressions easy to detect at link time.
