# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_gsc_regs.h

## Purpose
This header defines GSC/HECI register base addresses and status/control fields for several Xe platforms.

## Important APIs/data structures
- Base macros include `BMG_GSC_HECI1_BASE`, `MTL_GSC_HECI1_BASE`, `MTL_GSC_HECI2_BASE`, `DG1_GSC_HECI2_BASE`, `PVC_GSC_HECI2_BASE`, and `DG2_GSC_HECI2_BASE`.
- `HECI_H_CSR(base)` and bits such as interrupt enable/status/generate, ready, and reset define host control/status access.
- `HECI_FWSTS1(base)` through `HECI_FWSTS6(base)` define firmware status registers.
- Field masks decode firmware current state, proxy state, init complete, and related status.

## Control flow
There is no executable code. GSC initialization and diagnostics choose the platform base, read/write HECI control/status registers, and decode firmware status fields.

## Dependencies
It includes `<linux/compiler.h>`, `<linux/types.h>`, and `regs/xe_reg_defs.h`.

## Integration points
Xe GSC firmware loading, proxy, HECI submission, and HDCP GSC readiness paths use these registers to communicate with or diagnose the GSC firmware.

## Risks
Selecting the wrong platform base points HECI accesses at the wrong MMIO region. Firmware status bits are hardware/firmware ABI and must be decoded with the correct generation semantics.

## Test/build signals
Build coverage is GSC driver code. Runtime signals include GSC ready/init-complete status, successful HECI interrupts or polling, and useful firmware state diagnostics on failures.
