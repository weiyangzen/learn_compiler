# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_lrc_reg.h

## Purpose
`intel_lrc_reg.h` defines register-state indexes and descriptor constants for logical ring contexts. It lets LRC setup code write specific context image slots without duplicating magic offsets.

## Important APIs/Data Structures
- `CTX_*` macros index context-control, ring, timestamp, PDP, and power-clock-state slots in the LRC register state.
- `ASSIGN_CTX_PDP()` and `ASSIGN_CTX_PML4()` populate 32-bit PDP/PML4 address pairs from PPGTT page-directory DMA addresses.
- Indirect context default offset macros select generation-specific RCS indirect context locations.
- CSB status buffer constants define entry counts and read/write pointer masks.
- `MAX_CONTEXT_HW_ID`, `GEN11_MAX_CONTEXT_HW_ID`, `GEN12_MAX_CONTEXT_HW_ID`, and `XEHP_MAX_CONTEXT_HW_ID` define context ID allocation limits.

## Control Flow
The file contains macros only. `intel_lrc.c` uses the indexes during context image initialization and update, while submission backends can use CSB constants to parse execlists status buffers.

## Dependencies
It includes `linux/types.h` and relies on PPGTT helpers such as `i915_page_dir_dma_addr()` and `px_dma()` being visible where the assignment macros are used.

## Integration Points
`intel_lrc.c` consumes nearly every context index and assignment macro. Execlists status processing integrates with the CSB constants. Context ID allocation code uses the max-ID constants for generation-specific limits.

## Risks
Any incorrect index writes the wrong register image slot and can break context restore, ring pointers, address-space selection, or residency accounting. The assignment macros evaluate PPGTT structures and must be used only when the page directories are allocated and DMA-mapped.

## Test/Build Signals
Compile-time validation occurs through LRC and submission code. Runtime signals include correct context restore, CSB parsing, and no `lrc_check_regs()` warnings after submission or reset.
