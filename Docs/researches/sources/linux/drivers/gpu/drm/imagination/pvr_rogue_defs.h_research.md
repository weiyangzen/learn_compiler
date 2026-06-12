# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_defs.h

## Purpose
This header collects Rogue GPU platform-wide constants and helper macros used by the host driver and firmware interface. It defines firmware OS/thread identifiers, reset bit groups, page sizes, MMU context mappings, CAT base register address helpers, local/shared register limits, cache thresholds, and virtualization-related constants.

## Important APIs/Data Structures
- Firmware identity constants: `ROGUE_FW_MAX_NUM_OS`, `ROGUE_FW_HOST_OS`, `ROGUE_FW_GUEST_OSID_START`, and `ROGUE_FW_THREAD_*`.
- Reset groups: `ROGUE_CR_SOFT_RESET_DUST_n_CORE_EN`, `ROGUE_CR_SOFT_RESET_RASCALDUSTS_EN`, `ROGUE_S7_SOFT_RESET_*`, and `ROGUE_S7_SOFT_RESET2`.
- Page geometry: `ROGUE_BIF_PM_PHYSICAL_PAGE_*`, `ROGUE_BIF_PM_VIRTUAL_PAGE_*`, and `ROGUE_BIF_PM_FREELIST_BASE_ADDR_ALIGNSIZE`.
- Topology helpers: `ROGUE_REQ_NUM_DUSTS()`, `ROGUE_REQ_NUM_PHANTOMS()`, `ROGUE_REQ_NUM_BERNADOS()`, and `ROGUE_REQ_NUM_BLACKPEARLS()`.
- Register address helpers: `BIF_CAT_BASEX()` and `FWCORE_MEM_CAT_BASEX()`.
- Resource limits: `ROGUE_MAX_COMPUTE_SHARED_REGISTERS`, `ROGUE_MAX_VERTEX_SHARED_REGISTERS`, `ROGUE_MAX_PIXEL_SHARED_REGISTERS`, and `ROGUE_MAX_PER_KERNEL_LOCAL_MEM_SIZE_REGS`.

## Control Flow
There is no executable flow. Driver code uses these macros while configuring clocks, resets, MMU page sizes, firmware memory mappings, and hardware topology. Several macros encode conditional calculations, such as cache line conversion and cluster-to-dust/phantom rounding.

## Dependencies
The file includes `pvr_rogue_cr_defs.h` for the underlying hardware register constants and `<linux/bits.h>` for `BIT()`. It is a dependency of the broader firmware interface header and any code that needs common Rogue hardware constants.

## Integration Points
`pvr_rogue_fwif.h` includes this header for firmware-visible OS limits, DM sizing, reset/configuration values, and timer constants. Register programming paths rely on its clock/reset masks and CAT base helpers. Memory-management code depends on its PM page sizing and MMU context identifiers.

## Risks
- Reset group macros combine many hardware bits; an incorrect bit can reset too much or too little hardware.
- Topology rounding helpers assume Rogue cluster grouping rules. Reusing them for incompatible GPU generations would produce bad resource counts.
- `MMU_CONTEXT_MAPPING_FWPRIV` and `MMU_CONTEXT_MAPPING_FWIF` both map to zero; callers must understand that the distinction is semantic, not numeric.

## Test/Build Signals
- Build coverage verifies references to included register constants.
- Unit-style validation can check cluster-to-dust/phantom rounding and page-size constants.
- Hardware reset, power-management, and firmware boot tests provide the relevant integration signal because these constants are used during low-level GPU setup.
