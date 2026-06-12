# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_default.h

## Purpose

This generated AMDGPU register header records reset/default values for SDMA0 hardware block version 4.0. It is not executable code; it is a compile-time register database consumed by SDMA and ASIC initialization logic so driver code can compare, seed, or document the expected hardware state for SDMA0 registers.

The file covers the `sdma0_sdma0dec` address block and exports 259 `mmSDMA0_*_DEFAULT` or `mmSDMA_*_DEFAULT` constants. The values correspond to SDMA0 common registers, virtual memory and virtualization controls, power and clock controls, UTCL1 state, performance counters, error reporting, and per-context ring/IB register groups.

## Important APIs/Data Structures

The public API is entirely C preprocessor macros:

- Header guard: `_sdma0_4_0_DEFAULT_HEADER`.
- Default-value macros: `mmSDMA0_UCODE_ADDR_DEFAULT`, `mmSDMA0_CNTL_DEFAULT`, `mmSDMA0_STATUS_REG_DEFAULT`, `mmSDMA0_VERSION_DEFAULT`, and similar names.
- Shared SDMA block macros without the `0` instance marker: `mmSDMA_POWER_GATING_DEFAULT`, `mmSDMA_PGFSM_CONFIG_DEFAULT`, `mmSDMA_PGFSM_WRITE_DEFAULT`, and `mmSDMA_PGFSM_READ_DEFAULT`.
- Ring/context families: `mmSDMA0_GFX_*_DEFAULT`, `mmSDMA0_PAGE_*_DEFAULT`, `mmSDMA0_RLC0_*_DEFAULT`, and `mmSDMA0_RLC1_*_DEFAULT`.

Notable values include `mmSDMA0_VERSION_DEFAULT` as `0x00000400`, `mmSDMA0_ID_DEFAULT` as `0x00000001`, `mmSDMA0_CNTL_DEFAULT` as `0x00000002`, and `mmSDMA0_POWER_CNTL_DEFAULT` as `0x0003c000`. The context-register classification defaults are dense bitmaps, for example `mmSDMA0_CONTEXT_REG_TYPE0_DEFAULT` and `mmSDMA0_PUB_REG_TYPE*DEFAULT`, which define expected access/type metadata rather than simple control defaults.

## Control Flow

There is no runtime control flow. Inclusion flow is:

1. A C compilation unit includes this header directly or through a version-specific AMDGPU register include stack.
2. The preprocessor exposes constants for SDMA0 4.0 reset values.
3. Driver code can combine these defaults with offset macros from `sdma0_4_0_offset.h` and bit definitions from `sdma0_4_0_sh_mask.h` when programming or checking registers.

The macro order follows the hardware register layout: global SDMA registers first, then GFX context registers, PAGE context registers, RLC0 context registers, and RLC1 context registers.

## Dependencies

This header has no `#include` dependencies and does not require declarations from other files. It depends implicitly on the hardware register specification that generated the constants and on consumers using matching 4.0 offset/mask headers. It should be paired with `sdma0_4_0_offset.h` for register addresses and `sdma0_4_0_sh_mask.h` for bit-field operations.

## Integration Points

The integration surface is the AMDGPU kernel driver, especially SDMA initialization, diagnostics, context save/restore, virtualization, and register-access code that needs version-correct default values. The names align with the `mm` register macro convention used by AMD ASIC headers, allowing generic driver code to choose an ASIC-family header and then use consistent register names.

Version 4.0 includes `PAGE` queue/context defaults and `PHASE2_QUANTUM_DEFAULT`; these are absent from the listed 4.1 default header. Consumers must therefore select the matching register-version header instead of treating 4.0 and 4.1 as interchangeable.

## Risks

The main risk is silent hardware misprogramming if a constant is edited manually or paired with the wrong offset/mask header. Generated register values are tightly coupled to ASIC version and register layout. A wrong default for power, UTCL1, context status, or public/context register classification could cause initialization differences, broken context switching, invalid virtualization exposure, or misleading diagnostics.

The file contains only raw constants, so ordinary C type checking gives limited protection. Most values are untyped integer literals and errors surface only through build-time missing macros, runtime register behavior, or hardware validation.

## Test/Build Signals

Build signals are preprocessor-level: successful compilation of AMDGPU code that includes this header and references its macros. Useful validation checks include macro count consistency, matching macro names between default and offset headers, and comparison against AMD's generated register source. Runtime signals would come from SDMA init, ring tests, VM tests, suspend/resume, GPU reset, and diagnostics that read SDMA0 registers and compare expected defaults.
