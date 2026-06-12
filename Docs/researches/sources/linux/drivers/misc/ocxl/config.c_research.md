# Research: sources/linux/drivers/misc/ocxl/config.c

## Purpose
`config.c` parses and programs OCXL/OpenCAPI PCI configuration-space capabilities. It discovers IBM DVSEC structures, reads function and AFU descriptors, validates AFU metadata, configures PASID/ACTAG resources, sets transaction-layer parameters, and terminates PASIDs during context detach.

## Important APIs/data structures
The main APIs are `ocxl_config_read_function()`, `ocxl_config_check_afu_index()`, `ocxl_config_read_afu()`, ACTAG/PASID getters and setters, `ocxl_config_set_TL()`, `ocxl_config_terminate_pasid()`, and reset-reload helpers. Data structures filled by this code include `struct ocxl_fn_config` and `struct ocxl_afu_config`. Helpers locate DVSECs and read AFU template fields through the AFU information DVSEC.

## Control flow
Function read starts with PASID capability discovery, then locates TL, function, AFU-info, and optional vendor DVSECs and validates consistency. AFU reads select an AFU index, read template version/name/version/MMIO/LPC memory/control metadata, and validate names and BAR numbers. Resource setters write ACTAG/PASID base/count fields to function or AFU control DVSECs. TL setup exchanges host/device template capabilities with PowerNV helpers, writes send rates/capabilities into PCI config, passes receive configuration to firmware, and programs backoff timers. PASID termination writes the termination register and polls for completion.

## Dependencies
The file depends on PCI config-space access, PowerNV OCXL architecture helpers from `<asm/pnv-ocxl.h>`, OCXL config register definitions in `<misc/ocxl-config.h>`, and internal OCXL structures.

## Integration points
`core.c` calls these functions while opening/configuring OCXL functions and AFUs. `context.c` calls `ocxl_config_terminate_pasid()` during detach. External OCXL-library users can use exported config wrappers to avoid direct platform-specific calls.

## Risks
DVSEC offsets and bit fields are firmware/hardware ABI. AFU info reads poll a data-valid bit with a three-second timeout; bad hardware can stall configuration. LPC total memory uses `1ull << val32`, so extremely large architectural encodings are acknowledged as unrealistic. TL setup has endian-sensitive rate-buffer conversion.

## Test/build signals
Build requires PowerNV OCXL headers and PCI DVSEC definitions. Runtime signals include successful DVSEC discovery, AFU template reads, expected warnings for unknown template versions, ACTAG/PASID programming, TL setup success, and PASID termination completing before timeout.
