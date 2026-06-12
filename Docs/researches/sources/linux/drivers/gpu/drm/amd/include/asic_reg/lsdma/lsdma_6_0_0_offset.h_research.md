# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_6_0_0_offset.h

## Purpose

This header is the LSDMA 6.0.0 register offset map for the AMD DRM ASIC register include tree. It defines symbolic `regLSDMA_*` offsets for the `lsdma0_lsdma0dec` address block, whose comment records base address `0x45000`. The file is data-only: it gives driver code stable C preprocessor names for memory-mapped register addresses without embedding behavior.

Each hardware register gets a register offset macro and a companion `_BASE_IDX` macro. In this file all `_BASE_IDX` values are `0`, so consumers combine these names with AMDGPU register access helpers that understand register base-index tables.

## Important APIs and Data Structures

There are no functions, structs, or runtime data structures. The public API is the macro namespace:

- `regLSDMA_UCODE_ADDR`, `regLSDMA_UCODE_DATA`, and `regLSDMA_UCODE_CHECKSUM` identify microcode address/data/checksum registers.
- `regLSDMA_ERROR_INJECT_CNTL`, `regLSDMA_ERROR_INJECT_SELECT`, `regLSDMA_EDC_COUNTER`, `regLSDMA_EDC_COUNTER2`, `regLSDMA_ECC_CNTL`, and `regLSDMA_ERROR_LOG` expose error injection, ECC, and error-counter registers.
- `regLSDMA_STATUS_REG` through `regLSDMA_STATUS4_REG`, `regLSDMA_PIO_STATUS`, `regLSDMA_PF_PIO_STATUS`, and `regLSDMA_VF_PIO_STATUS` provide status and diagnostic register locations.
- `regLSDMA_RB_RPTR_FETCH*`, `regLSDMA_IB_OFFSET_FETCH`, and the `regLSDMA_QUEUE{0,1}_*` groups define queue ring buffer, indirect buffer, doorbell, preemption, writeback, watermark, and mid-command save/restore registers.
- `regLSDMA_UTCL1_*`, `regLSDMA_PHYSICAL_ADDR_*`, `regLSDMA_ATOMIC_*`, and `regLSDMA_RELAX_ORDERING_LUT` cover address translation, XNACK, invalidation, atomic, and ordering controls.
- `regLSDMA_POWER_GATING`, `regLSDMA_PGFSM_*`, `regLSDMA_MEM_POWER_CTRL`, `regLSDMA_CLK_CTRL`, `regLSDMA_CNTL`, and `regLSDMA_CHICKEN_BITS*` expose power, clock, global control, and workaround registers.

The offset values are register-index values, not byte offsets in ordinary C pointer arithmetic. Typical AMDGPU code treats these macros as register IDs passed to MMIO read/write helpers.

## Control Flow

The header has no executable control flow. Compile-time flow is limited to an include guard, `_lsdma_6_0_0_OFFSET_HEADER`, that prevents duplicate macro definition during preprocessing.

Logical hardware-control sequencing is implied by register grouping. Initialization code would normally program global LSDMA controls and queue ring-buffer base/pointer registers, runtime command submission would update doorbells or write pointers, and recovery/debug paths would read status, error, and preemption registers. That sequencing lives in consumers, not this file.

## Dependencies

This file has no `#include` dependencies. It depends on external generated-register conventions:

- AMD ASIC headers name register offsets as `reg<block>_<register>`.
- Each offset has a corresponding `reg..._BASE_IDX`.
- Bit layout for many of these registers is expected to come from a matching shift/mask header, especially `lsdma_6_0_0_sh_mask.h`.

The license block is MIT-style AMD register-header boilerplate and does not affect compilation.

## Integration Points

Consumers include this file when targeting LSDMA 6.0.0 hardware and use these macros with AMDGPU register access wrappers. The most important integration points are:

- Queue setup and scheduling, via `regLSDMA_QUEUE0_*` and `regLSDMA_QUEUE1_*`.
- PIO transfer setup, via `regLSDMA_PIO_SRC_ADDR_*`, `regLSDMA_PIO_DST_ADDR_*`, `regLSDMA_PIO_COMMAND`, `regLSDMA_PIO_CONSTFILL_DATA`, and `regLSDMA_PIO_CONTROL`.
- Interrupt, clock, memory-power, and global control paths, via `regLSDMA_INT_CNTL`, `regLSDMA_MEM_POWER_CTRL`, `regLSDMA_CLK_CTRL`, and `regLSDMA_CNTL`.
- GPU virtual memory and translation diagnostics, via the `regLSDMA_UTCL1_*` and physical-address registers.
- Hardware bring-up, diagnostics, and RAS-style flows, via microcode, ECC, EDC, performance-counter, and error-log registers.

Relative to the adjacent 7.0.0 offset map, the 6.0.0 map includes `regLSDMA_VF_PIO_STATUS`, `regLSDMA_GB_ADDR_CONFIG`, and `regLSDMA_GB_ADDR_CONFIG_READ`, while it does not include `regLSDMA_DCC_CNTL`.

## Risks

The main risk is version mismatch. Several names shared with `lsdma_7_0_0_offset.h` have different offsets, including PIO, interrupt, clock/control, queue context, doorbell, writeback poll address, and queue management registers. Accidentally using this 6.0.0 map on a 7.0.0 target can direct MMIO accesses to the wrong register.

The file provides offsets only. Field-level reads and writes must use matching shift/mask definitions; otherwise callers may preserve or modify the wrong bits. Reserved and dummy registers are named, but this file does not document hardware side effects, write-one-to-clear behavior, volatility, or required ordering.

Because the header is macro-only, compiler type checking cannot distinguish an LSDMA offset from another block's offset or from a byte address. Reviewers must verify that consumers pass these values to the correct register helpers.

## Test and Build Signals

There is no standalone unit test for this header. Useful validation signals are:

- Preprocessor/build success for AMDGPU code that includes the header with `lsdma_6_0_0_sh_mask.h`.
- Absence of duplicate macro redefinition warnings when combined with other ASIC headers.
- Runtime hardware smoke tests that initialize LSDMA queues, issue PIO/copy work, handle doorbells, and read status/error registers on LSDMA 6.0.0 hardware.
- Register-header consistency checks confirming every active offset macro has the expected `_BASE_IDX` companion and that 6.0.0 consumers do not mix in 7.0.0 offsets.
