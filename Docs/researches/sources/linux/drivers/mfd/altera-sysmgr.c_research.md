# Research: sources/linux/drivers/mfd/altera-sysmgr.c

## Purpose
Implements the Altera/Intel SoCFPGA System Manager regmap provider. It maps a System Manager MMIO region or, for Stratix 10, routes protected register reads/writes through secure monitor calls.

## Important APIs/Data Structures
- `struct altr_sysmgr` stores the exported regmap.
- `s10_protected_reg_read()` and `s10_protected_reg_write()` call `arm_smccc_smc()` with Intel SiP register access IDs.
- `altr_sysmgr_regmap_cfg` defines 32-bit, stride-4, fast single-read/write regmap access.
- `altr_sysmgr_regmap_lookup_by_phandle()` is exported for consumers to find the probed sysmgr regmap by phandle or current node.

## Control Flow
Core init registers the platform driver early. Probe allocates state, reads the memory resource, sets `max_register`, and selects either an SMC-backed custom regmap for `altr,sys-mgr-s10` or an MMIO regmap for older `altr,sys-mgr`. It stores the regmap in driver data. Consumers later locate the device by OF node and receive the same regmap.

## Dependencies
Depends on platform resources, OF phandles, regmap MMIO/custom callbacks, ARM SMCCC for protected S10 access, and the syscon-style consumer model.

## Integration Points
Other SoCFPGA drivers call `altr_sysmgr_regmap_lookup_by_phandle()` to manipulate System Manager fields without mapping the registers themselves. For S10, the integration boundary is firmware/EL3 rather than direct MMIO writes.

## Risks
The lookup returns `-EPROBE_DEFER` until the provider has probed, so consumers must handle deferral. S10 callbacks require physical addresses and secure firmware support. Incorrect resource sizing or stride values can expose invalid offsets through the regmap.

## Test/Build Signals
Build with SoCFPGA System Manager support, regmap, OF, and SMCCC on S10. Runtime checks include provider probe, successful consumer phandle lookup, MMIO reads on non-S10, and SMC status return handling on S10.
