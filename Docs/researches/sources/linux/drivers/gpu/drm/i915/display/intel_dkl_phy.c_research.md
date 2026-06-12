# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dkl_phy.c

## Purpose
`intel_dkl_phy.c` provides serialized accessors for Dekel PHY registers. Dekel PHY register access requires selecting a HIP index for a Type-C port and bank before reading or writing the target MMIO register, so this file centralizes the index programming and locking.

## Important APIs/data structures
The exported functions are `intel_dkl_phy_init()`, `intel_dkl_phy_read()`, `intel_dkl_phy_write()`, `intel_dkl_phy_rmw()`, and `intel_dkl_phy_posting_read()`. The key argument type is `struct intel_dkl_phy_reg`, whose helper macros provide the target TC port, bank index, and MMIO register through `DKL_REG_TC_PORT(reg)`, `DKL_REG_MMIO(reg)`, and `reg.bank_idx`.

Synchronization uses `display->dkl.phy_lock`, initialized by `intel_dkl_phy_init()`.

## Control flow
`intel_dkl_phy_init()` initializes the spinlock. Each accessor takes the spinlock, calls `dkl_phy_set_hip_idx()`, performs the requested MMIO operation, and releases the spinlock. `dkl_phy_set_hip_idx()` validates the TC port range with `drm_WARN_ON()` and writes `HIP_INDEX_REG(tc_port)` with `HIP_INDEX_VAL(tc_port, reg.bank_idx)`.

The read path returns the value from `intel_de_read()`. The write path calls `intel_de_write()`. The RMW path delegates to `intel_de_rmw()`. The posting-read path calls `intel_de_posting_read()` and discards the value.

## Dependencies
The file depends on DRM device/print helpers, i915 display MMIO helpers, `intel_dkl_phy_regs.h` for Dekel register encoding, and `struct intel_display` state containing the Dekel PHY lock.

## Integration points
Dekel PHY code is used by display PHY and Type-C/DDI programming paths that need access to PHY banks. It shields callers from HIP index sequencing and lock ordering for indexed PHY register access.

## Risks
The HIP index is shared per TC port, so missing serialization can cause one access to read or write the wrong bank. Invalid TC port values are warned and then skipped in index programming, but the outer accessor still proceeds to the MMIO operation; callers should provide valid encoded registers. These helpers run under a spinlock, so the underlying MMIO helpers and call contexts must be suitable for that locking.

## Test/build signals
Build signals include matching declarations in the header and availability of Dekel register macros. Runtime signals include correct PHY programming during Type-C/DDI link bring-up, no invalid-port warnings, and stable behavior under concurrent PHY access.
