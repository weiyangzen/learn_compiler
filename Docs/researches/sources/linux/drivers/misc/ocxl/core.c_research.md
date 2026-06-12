# Research: sources/linux/drivers/misc/ocxl/core.c

## Purpose
`core.c` is the OCXL function/AFU core. It opens an OCXL PCI function, configures function-level resources, discovers AFUs, allocates per-AFU ACTAG and PASID ranges, maps MMIO areas, activates AFUs, and tears everything down.

## Important APIs/data structures
Public APIs include `ocxl_function_open()`, `ocxl_function_close()`, `ocxl_function_afu_list()`, `ocxl_function_fetch_afu()`, `ocxl_function_config()`, `ocxl_afu_config()`, `ocxl_afu_get()`, `ocxl_afu_put()`, `ocxl_afu_set_private()`, and `ocxl_afu_get_private()`. Core state uses `struct ocxl_fn`, `struct ocxl_afu`, krefs, IDRs, resource lists, BAR usage counters, and AFU MMIO address fields.

## Control flow
Opening verifies radix MMU support, allocates/configures a function, registers a function device, scans AFU indexes, checks template presence, initializes each AFU, and reports the count. Function configuration enables PCI, reads config, sets a device name, assigns function ACTAGs/PASIDs, sets up the OCXL link, and configures TL. AFU configuration reads AFU metadata, assigns ACTAG/PASID subranges, reserves needed BARs, maps global MMIO, computes per-process MMIO start and IRQ base offset, then enables the AFU. Closing removes each AFU, force-detaches contexts, disables AFUs, releases resources, tears down the link, disables PCI, and unregisters the function device.

## Dependencies
The file depends on OCXL config, link, PASID/ACTAG allocation, context, and MMIO helpers plus PCI, device core, IDR, kref, and radix MMU feature checks.

## Integration points
PCI probing code outside this subset calls `ocxl_function_open()` and later registers AFU files through `file.c`. `context.c` holds AFU references for active contexts. `config.c` provides all hardware descriptor and register programming functions.

## Risks
Resource allocation spans PCI regions, ACTAGs, PASIDs, link setup, and MMIO mapping; teardown must reverse partial successes. BAR usage reference counts protect shared function BARs across multiple AFUs. The code only supports radix MMU; hash MMU fails probe. AFU initialization failures are logged and skipped, allowing other AFUs to continue.

## Test/build signals
Build requires all OCXL aggregate objects. Runtime signals include function open success, link setup, TL configuration, AFU count logging, AFU MMIO mapping, AFU enablement, file/sysfs registration by callers, and leak-free teardown during unbind.
