# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_hw_error_regs.h

## Purpose
This header defines hardware error reporting registers for Xe GT, device, firmware, and SoC error paths, including correctable, nonfatal, and fatal register groups.

## Important APIs/Data Structures
It provides address macros such as `HEC_UNCORR_ERR_STATUS(base)`, `ERR_STAT_GT_REG(x)`, `DEV_ERR_STAT_REG(x)`, `ERR_STAT_GT_VECTOR_REG(hw_err, x)`, and `SOC_LOCAL_ERR_STAT_REG(base, hw_err)`. Bit masks include GT error bits like `GUC_COR_ERR`, `SLM_COR_ERR`, `GUC_FAT_ERR`, SoC bits like `SOC_SLAVE_IEH`, and aggregate masks `PVC_COR_ERR_MASK` and `PVC_FAT_ERR_MASK`.

## Control Flow
There is no executable control flow. `_PICK_EVEN` is used inside macros so callers can select paired status/vector registers based on an index or error class.

## Dependencies
The file expects `XE_REG`, `REG_BIT`, and `_PICK_EVEN` to be available through including contexts; it does not include `xe_reg_defs.h` itself.

## Integration Points
Hardware error collection code uses these definitions to map interrupt/error classification to GT status, device status, SoC global/local status, and firmware-reported error payload registers.

## Risks
The macros mix raw numeric bases and `XE_REG()` wrappers, so users must know whether a symbol is an address fragment or a typed register. Incorrect hardware error class values can make `ERR_STAT_GT_VECTOR_REG` or `SOC_LOCAL_ERR_STAT_REG` inspect the wrong fatal/correctable bank.

## Test/Build Signals
Compile coverage comes from Xe error handling code that includes this header. Runtime evidence is correct decoding of hardware error interrupts and firmware error reports on platforms supporting these registers.
