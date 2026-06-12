# Research: sources/linux/drivers/media/platform/imagination/e5010-mmu-regs.h

## Purpose
This header is the register map contract for the Imagination E5010 JPEG encoder MMU block. It provides offsets, array strides, entry counts, masks, shifts, repeat counts, and the MMU register-space byte size used by the E5010 driver code when programming address translation, tiling, faults, throttling, and statistics.

## Important APIs/Data Structures
- There are no functions or structs; all exported interface is preprocessor definitions.
- Register groups include directory base addresses, tile configuration and ranges, `MMU_CONTROL0`, `MMU_CONTROL1`, bank index, request priority and throttling, address control, configuration/status, fault selection, protocol fault, bandwidth counters, stall counters, latency counters, statistics control, and MMU version.
- `MMU_BYTE_SIZE` declares the expected mapped register span as `0x01D4`.
- Field definitions follow a consistent `*_MASK` and `*_SHIFT` naming pattern, with `*_NO_REPS` and `*_SIZE` for repeated bitfields.

## Control Flow
There is no runtime control flow in this file. Its control effect is indirect: included C files use these constants to compose MMU register reads and writes in a deterministic order.

## Dependencies
- Depends only on preprocessor inclusion and the driver code that includes it.
- `MMU_MMU_ADDRESS_CONTROL_TRUSTED` uses `IMG_TRUE`, so a including translation unit must provide that symbol before this macro is consumed.

## Integration Points
- Integrates with the E5010 JPEG encoder hardware programming layer through register offsets and field definitions.
- Fault/status definitions are the expected bridge between MMU interrupt/error handling and diagnostic messages.
- Tiling and address-control fields are integration points with DMA/IOMMU address setup.

## Risks
- Because all values are raw hardware constants, incorrect masks or shifts would silently corrupt register programming.
- The `IMG_TRUE` dependency is not declared in this header, so include ordering or missing shared type definitions can break builds.
- Repeated fields such as flush, invalidation, bank index, and protocol fault bits require callers to apply repeat count and field size correctly.

## Test/Build Signals
- Compile coverage should include any E5010 files that include this header to catch missing `IMG_TRUE` and macro name drift.
- Runtime validation needs MMU enable/bypass paths, fault-clear paths, and statistics reads to confirm offsets match hardware.
