# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dkl_phy.h

## Purpose
`intel_dkl_phy.h` declares the Dekel PHY register access API. It exposes typed helpers for initialization, read, write, read-modify-write, and posting reads of indexed Dekel PHY registers.

## Important APIs/data structures
The header includes `intel_dkl_phy_regs.h`, which defines `struct intel_dkl_phy_reg` and the associated register encoding helpers. It declares `intel_dkl_phy_init()`, `intel_dkl_phy_read()`, `intel_dkl_phy_write()`, `intel_dkl_phy_rmw()`, and `intel_dkl_phy_posting_read()`.

## Control flow
The header has no executable flow. Its API contract requires callers to initialize the PHY lock once through `intel_dkl_phy_init()` before using the register accessors. The implementation handles HIP index selection and locking for each access.

## Dependencies
The header depends on `linux/types.h`, `intel_dkl_phy_regs.h`, and an opaque `struct intel_display`. Including the register header is necessary because function prototypes use `struct intel_dkl_phy_reg` by value.

## Integration points
Display PHY, DDI, and Type-C code include this header to perform Dekel PHY accesses while staying independent of the underlying indexed-register sequence.

## Risks
The API accepts register descriptors by value, so callers must construct descriptors with the correct TC port and bank. Access before lock initialization or with invalid descriptors can produce warnings or wrong hardware accesses.

## Test/build signals
Compile-time signals include complete `struct intel_dkl_phy_reg` visibility and prototype consistency. Runtime validation comes from link training, PHY programming, and absence of Dekel invalid-port warnings.
