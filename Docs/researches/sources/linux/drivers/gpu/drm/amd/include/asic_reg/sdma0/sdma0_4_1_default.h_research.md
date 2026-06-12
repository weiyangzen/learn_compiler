# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_1_default.h

## Purpose

This generated AMDGPU register header records reset/default values for SDMA0 hardware block version 4.1. It provides compile-time constants for the `sdma0_sdma0dec` address block so SDMA 4.1 driver code can use the expected hardware defaults without hard-coding numeric values in implementation files.

The file exports 215 default-value macros. Its surface is similar to the SDMA 4.0 default header but reflects 4.1-specific register availability and default values.

## Important APIs/Data Structures

The public API is C preprocessor macros:

- Header guard: `_sdma0_4_1_DEFAULT_HEADER`.
- Default-value macros such as `mmSDMA0_UCODE_ADDR_DEFAULT`, `mmSDMA0_CNTL_DEFAULT`, `mmSDMA0_STATUS_REG_DEFAULT`, `mmSDMA0_VERSION_DEFAULT`, and `mmSDMA0_GFX_RB_CNTL_DEFAULT`.
- Shared SDMA power-gating defaults: `mmSDMA_POWER_GATING_DEFAULT`, `mmSDMA_PGFSM_CONFIG_DEFAULT`, `mmSDMA_PGFSM_WRITE_DEFAULT`, and `mmSDMA_PGFSM_READ_DEFAULT`.
- Context families: `mmSDMA0_GFX_*_DEFAULT`, `mmSDMA0_RLC0_*_DEFAULT`, and `mmSDMA0_RLC1_*_DEFAULT`.

Notable 4.1 values include `mmSDMA0_VERSION_DEFAULT` as `0x00000401`, `mmSDMA0_POWER_CNTL_DEFAULT` as `0x4003c050`, and `mmSDMA0_PUB_REG_TYPE2_DEFAULT` as `0x0fc66880`. The file omits some 4.0-surface defaults such as `mmSDMA0_VF_ENABLE_DEFAULT`, `mmSDMA0_PHASE2_QUANTUM_DEFAULT`, and the `mmSDMA0_PAGE_*_DEFAULT` block.

## Control Flow

There is no runtime control flow. The preprocessor makes constants available to AMDGPU code selected for SDMA 4.1 hardware. Consumers can combine the values with 4.1 register offsets when initializing, checking, or documenting SDMA0 state.

The macro ordering follows the register map: global/common SDMA registers first, then GFX queue/context defaults, then RLC0 and RLC1 queue/context defaults. The absence of a PAGE block changes the sequence compared with the 4.0 default header.

## Dependencies

The header has no `#include` dependencies. It depends semantically on the SDMA0 4.1 hardware specification and on consumers pairing it with matching SDMA 4.1 offsets. No 4.1 shift/mask header is included in the listed work item, so field-level consumers may need another generated companion file elsewhere in the source tree.

The constants should not be mixed with SDMA 4.0 headers because several defaults and register groups differ.

## Integration Points

This header integrates with AMDGPU SDMA 4.1 ASIC support: microcode handling, VM context setup, power and clock control, UTCL1 configuration, error/status reporting, performance counters, and queue context initialization. The repeated GFX/RLC0/RLC1 defaults support similar setup flows for each SDMA context queue.

The value deltas from 4.0 are important integration signals. `VERSION` identifies 4.1, `POWER_CNTL` changes default power behavior, and `PUB_REG_TYPE2` changes public register classification. Code choosing between SDMA 4.0 and 4.1 should rely on the correct header set.

## Risks

The main risks are stale generated data, accidental manual edits, or use with the wrong ASIC version. Since all exports are untyped macros, value-level mistakes can compile and only fail through hardware behavior. Power, public-register classification, UTCL1, and queue context defaults are particularly sensitive because they influence initialization and access policy.

Another risk is assuming all SDMA 4.x headers have the same register surface. This file does not define PAGE context defaults or `VF_ENABLE_DEFAULT`, so shared code must be guarded by the selected ASIC version or by available macros.

## Test/Build Signals

Build signals include successful AMDGPU compilation for SDMA 4.1 paths and no missing default macro references. Static validation can compare default macro names against the 4.1 offset header and check generated values against the upstream register database. Runtime signals include SDMA ring initialization, IB tests, VM operations, reset/suspend-resume, power-management transitions, and register readback or debug dumps on SDMA 4.1 hardware.
