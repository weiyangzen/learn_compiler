# Research: sources/linux/drivers/dma/amd/qdma/qdma.h

## Purpose
This header defines the software contract for the AMD QDMA dmaengine driver. It centralizes register-field metadata, indirect-context formats, DMA descriptor layouts, queue and interrupt-ring state structures, and key constants needed by `qdma.c` to drive the hardware.

## Important APIs and data structures
- Register metadata:
  `enum qdma_reg_fields`, `enum qdma_regs`, `struct qdma_reg_field`, and `struct qdma_reg` describe how logical fields and register blocks are addressed. These are the basis for the generic field extraction and insertion helpers in the C file.
- Context types:
  `enum qdma_ctxt_type` and `enum qdma_ctxt_cmd` enumerate the indirect context spaces and operations supported by the hardware command register.
- Context payloads:
  `struct qdma_ctxt_sw_desc`, `struct qdma_ctxt_intr`, and `struct qdma_ctxt_fmap` represent the software descriptor queue context, interrupt aggregation context, and function map context programmed during probe and channel allocation.
- Descriptor formats:
  `struct qdma_mm_desc` is the on-ring 32-byte hardware descriptor used for memory-mapped transfers.
  `struct qdma_mm_vdesc` is the software transaction state layered on top of `virt_dma_desc`.
- Queueing state:
  `struct qdma_queue` stores per-channel dmaengine state, queue identity, register offsets, coherent descriptor ring pointers, current indices, and partially queued virtual descriptors.
- Interrupt state:
  `struct qdma_intr_ring` stores coherent interrupt ring allocation, color/index tracking, vector naming, and MSI-X-related metadata.
- Device state:
  `struct qdma_device` ties together the platform device, dmaengine registration, register maps, queue arrays, interrupt rings, queue counts, IRQ layout, and function ID.

## Control flow
The header does not execute control flow itself, but it dictates how the implementation is structured. `qdma.c` uses the register enums and field descriptors to build generic `qdma_get_field()` and `qdma_set_field()` helpers, then serializes all context programming through `struct qdma_device`. Probe populates `qdma_device`, allocates `qdma_queue` arrays for both directions, and later fills `qdma_mm_desc` entries while advancing each `qdma_mm_vdesc`.

The queue and interrupt structs also shape the completion flow: `qdma_queue` carries software producer/consumer state, while `qdma_intr_ring` tracks the coherent aggregation ring consumer position and color flip logic used during queue IRQ handling.

## Dependencies
- Linux core headers: `bitfield.h`, `dmaengine.h`, `kernel.h`, `platform_device.h`, and `regmap.h`.
- Internal dmaengine helper layer via `../../virt-dma.h`.
- External register layout tables referenced from `qdma.c` such as `qdma_regfs_default` and `qdma_regos_default`; this header defines the types those tables populate.

## Integration points
- Consumed directly by `sources/linux/drivers/dma/amd/qdma/qdma.c`.
- Bridges platform data, dmaengine virtual descriptors, coherent DMA memory, and register programming in one shared vocabulary.
- The `qdma_device` shape is the main handoff object between platform probe/remove logic and all per-channel dmaengine operations.

## Risks
- The header hard-codes several hardware assumptions such as default ring size, descriptor size, indirect context register map length, and interrupt ring geometry. Hardware revisions that diverge would need matching layout updates.
- Field definitions are correctness-critical. A single bad bit range in `enum qdma_reg_fields` or the associated tables can silently misprogram queue enablement, descriptor bases, or interrupt vectors.
- `struct qdma_mm_vdesc` and `struct qdma_queue` encode nontrivial in-flight state such as scatterlist offsets and pending descriptor counts; misuse in the implementation can produce subtle completion bugs.

## Test/build signals
- Build signal: the header is kernel-facing and uses packed/le types, counted arrays, and `virt-dma` structures expected by the Linux DMA subsystem.
- Integration signal: the constants and structure fields line up with the regmap-based driver in `qdma.c`, so successful compilation and module registration depend on this header remaining consistent with that implementation.
