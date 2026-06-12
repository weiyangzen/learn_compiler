# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_gtt.c

## Purpose
This file implements mock GGTT and PPGTT address spaces for i915 selftests. The operations are intentionally lightweight: they satisfy VM interfaces without programming real page tables.

## Important APIs/data structures
`mock_ppgtt()` allocates an `i915_ppgtt`, initializes its `i915_address_space`, and installs mock allocation, clear, insert, bind, unbind, and cleanup hooks. `mock_init_ggtt()` initializes a test `i915_ggtt` with fake GMADR and total sizes. `mock_fini_ggtt()` finalizes the address space. Mock bind functions set PPGTT bound flags and reject global bind for PPGTT with `GEM_BUG_ON()`.

## Control flow
PPGTT creation allocates memory, fills VM identity fields and sizes, assigns page-table DMA allocators and no-op callbacks, then calls `i915_address_space_init()`. GGTT initialization fills resource limits and VM callbacks before address-space init. Finalization delegates to `i915_address_space_fini()`.

## Dependencies
It depends on `mock_gtt.h`, i915 VM structures, page-table DMA helpers, `DEFINE_RES_MEM`, and GEM assertion macros.

## Integration points
The mock GEM device installs a GGTT from this file and tests can allocate mock PPGTTs for VM-facing code paths.

## Risks
No-op insert/clear/unbind behavior means tests using this layer cannot validate real page-table programming or TLB behavior. Bound flags may be the only visible side effect.

## Test/build signals
Selftests should be able to initialize and destroy mock address spaces without resource leaks or `GEM_BUG_ON()` failures.
