# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme_masks.h

## Purpose
This large auto-generated header defines bitfield shifts and masks for the core `MME` block. It describes how software encodes tensor addresses, ROI geometry, loop strides, datatype flags, command control, debug state, interrupt/status masks, and multiple shadow copies of the same execution descriptor format.

## Important APIs/data structures
The file is a pure macro interface, but it reveals the logical data structures programmed into the MME.

- `MME_ARCH_*`: the primary execution descriptor fields. These cover base addresses for A/B/CIN/COUT/BIAS, `HEADER` control bits, kernel sizes, associated dimensions, quantization fields (`GEMMLOWP_*`), ROI base/size/stride data for A/B/C, sync-object messaging, padding, iteration count, and bubbles-per-split.
- `MME_ARCH_HEADER_*`: the densest control register, exposing signal control, transpose/lower-A flags, accumulation behavior, load/store enables, address advancement, compression, mask handling, and input/output datatype selection.
- `MME_CMD`, `MME_RESET`, `MME_STALL`, `MME_SM_BASE_ADDRESS_*`, `MME_DBGMEM_*`: command and debug-memory controls for executing or inspecting the engine.
- `MME_STORE_MAX_CREDIT`, `MME_AGU`, `MME_SBA/SBB/SBC/WBC`, `*_CONTROL_DATA`, `MME_TE`, `MME_TE2DEC`: internal datapath and transport controls.
- `MME_REI_*`, `MME_SEI_*`, `MME_SPI_*`: interrupt/error/status reporting and masking.
- `MME_SHADOW_0_*` through `MME_SHADOW_3_*`: four shadow copies of nearly the entire architectural descriptor, implying preloaded or pipelined command contexts.

## Control flow
The header itself has no code, but its organization implies the MME execution model:

1. Software builds a descriptor by filling architectural registers for operands, geometry, datatypes, and synchronization.
2. Software may stage multiple descriptors into shadow banks.
3. Command/reset/stall registers control when the engine consumes those descriptors.
4. Status and interrupt registers report progress, readiness, or failure.
5. Debug memory and shadow state allow post-mortem inspection or pipeline management.

## Dependencies
- Address definitions from `mme_regs.h` are required to actually access the fields described here.
- Driver-side packing logic must combine values with these masks correctly.
- The hardware command format documented by the MME RTL or firmware contract underlies the meaning of each field.

## Integration points
- Central to any code that programs MME workloads on Goya.
- Closely tied to tensor/ROI preparation logic, synchronization objects, queue submission, and interrupt handling.
- Shadow register families indicate integration with higher-level scheduling or prefetch logic that can prepare multiple jobs ahead of execution.

## Risks
- The breadth of the header makes it easy to misuse a field or confuse closely related A/B/C descriptor components.
- Shadow-bank duplication increases the chance of writing the wrong register family during multi-buffered execution.
- There are many value-only fields with full-width masks; callers must know semantic bounds that the header cannot enforce.
- As auto-generated content, any apparent naming oddities or omissions should be treated as generator/spec issues, not hand-edited locally.

## Test/build signals
- Build signal: successful compilation of descriptor-building code against the macro set.
- Runtime signal: correct execution depends on hardware producing expected results after `MME_CMD` and exposing sane values in `ARCH_STATUS`, interrupt, and debug-memory registers.
- Structural signal: repeated shadow-bank field families mirror the primary descriptor layout, strongly suggesting a hardware pipeline feature that should be reflected in test coverage.
