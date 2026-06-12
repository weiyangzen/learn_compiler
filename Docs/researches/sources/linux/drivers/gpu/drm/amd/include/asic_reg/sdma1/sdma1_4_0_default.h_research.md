# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_default.h

## Purpose

This generated AMDGPU register header records reset/default values for the SDMA1 4.0 register block. It is not executable code; it is a compile-time catalog of `mmSDMA1_*_DEFAULT` constants that other SDMA initialization, bring-up, diagnostics, or generated-register tooling can compare against hardware state or use as known reset baselines.

The file is scoped to the `sdma1_sdma1dec` address block. It complements the related SDMA1 4.0 offset and shift/mask headers by supplying expected values rather than register addresses or bitfield layout.

## Important APIs/Data Structures

- Include guard: `_sdma1_4_0_DEFAULT_HEADER`.
- Public register default macros: `mmSDMA1_UCODE_ADDR_DEFAULT`, `mmSDMA1_VM_CNTL_DEFAULT`, `mmSDMA1_CNTL_DEFAULT`, `mmSDMA1_STATUS_REG_DEFAULT`, and related `mmSDMA1_*_DEFAULT` constants.
- Context/public access classification defaults: `mmSDMA1_CONTEXT_REG_TYPE0_DEFAULT` through `TYPE3`, and `mmSDMA1_PUB_REG_TYPE0_DEFAULT` through `TYPE3`.
- Engine and memory-system defaults: power, clock, control, GB address config, EDC, UTCL1, atomic, performance counter, MMHUB trust, IOV log, and error-log registers.
- Queue context defaults: repeated GFX, PAGE, RLC0, and RLC1 groups with ring-buffer, indirect-buffer, doorbell, watermark, preempt, context-save, AQL, pointer-update, and mid-command registers.

## Control Flow

There is no runtime control flow. The C preprocessor makes these constants available to compilation units that include this header. Driver code using the matching offset and mask headers can combine:

- an address macro from `sdma1_4_0_offset.h`,
- field masks/shifts from `sdma1_4_0_sh_mask.h`, and
- a reset value from this default header.

The macro layout follows the hardware register order: common SDMA1 engine registers first, then queue-context register families for GFX, PAGE, RLC0, and RLC1.

## Dependencies

This file has no `#include` dependencies and defines only numeric macros. Its semantic dependencies are the hardware register specification and the companion SDMA1 4.0 generated headers:

- `sdma1_4_0_offset.h` for register offsets.
- `sdma1_4_0_sh_mask.h` for bitfield shifts and masks.

Because the macro namespace uses `mmSDMA1_*`, including incompatible SDMA1 version headers in the same translation unit can cause macro redefinition conflicts.

## Integration Points

The constants integrate with AMDGPU SDMA code that needs reset-state knowledge for SDMA1 4.0 ASICs. Likely consumers are register programming helpers, debug dumps, verification tables, or generated init logic that already knows how to address SDMA1 registers through the `mmSDMA1_*` names.

The queue defaults are especially relevant to SDMA ring setup. `*_RB_CNTL_DEFAULT`, `*_IB_CNTL_DEFAULT`, `*_CONTEXT_STATUS_DEFAULT`, `*_RB_WPTR_POLL_CNTL_DEFAULT`, and `*_RB_AQL_CNTL_DEFAULT` describe reset baselines for each supported SDMA1 queue family before runtime code programs actual ring addresses, write pointers, doorbells, and polling addresses.

## Risks

- Defaults are hardware-version-specific. Reusing these values for SDMA1 4.2.2 or another SDMA generation can silently program or validate the wrong state.
- The defaults are raw register values. Callers must use the matching shift/mask definitions to interpret individual fields safely.
- Some nonzero defaults are functional hardware policy, such as power, clock, EDC, UTCL1, status, polling, AQL, and dummy-register values. Treating zero as the expected reset value for all registers would be incorrect.
- Generated headers can drift from firmware or silicon behavior. Mismatches generally appear as hardware bring-up, suspend/resume, virtualization, or diagnostics failures rather than compile errors.

## Test/Build Signals

- Build signal: this header should preprocess cleanly when included by AMDGPU sources that expect SDMA1 4.0 register defaults.
- Compile-time signal: macro names must remain synchronized with the matching offset and shift/mask headers; missing macros surface as compile errors in consumers.
- Runtime signal: register dump comparison, GPU initialization, ring setup, suspend/resume, and SDMA queue bring-up on SDMA1 4.0 hardware are the meaningful validation points.
- No standalone unit tests are implied by this header because it contains no functions or stateful logic.
