# Research: sources/linux/include/uapi/linux/papr_pdsm.h

## Purpose
This header defines the PAPR SCM NVDIMM specific method payload ABI used with libnvdimm `ND_CMD_CALL`. It describes the PDSM envelope payloads for health reporting and SMART error injection on IBM Power systems.

## Important APIs/Data Structures
`ND_PDSM_PAYLOAD_MAX_SIZE` fixes the payload area at 184 bytes. `struct nd_papr_pdsm_health` reports extension flags, armed/shutdown/restore/scrub/lock/encryption status, health level, fuel gauge, and DIMM DSC. `struct nd_papr_pdsm_smart_inject` carries injection flags and enables. `enum papr_pdsm` defines `PAPR_PDSM_HEALTH` and `PAPR_PDSM_SMART_INJECT`. `union nd_pdsm_payload` and `struct nd_pkg_pdsm` form the PDSM-specific header and payload after the generic `struct nd_cmd_pkg`.

## Control Flow
Userspace constructs an `ND_CMD_CALL` package with the PAPR SCM family and a PDSM command. The generic libnvdimm header precedes `struct nd_pkg_pdsm`, whose `cmd_status` is returned by firmware/kernel handling. The command selects which union member is meaningful.

## Dependencies
The header includes `<linux/types.h>` and `<linux/ndctl.h>`. It relies on libnvdimm command packaging and uses packed structures to preserve exact envelope layout.

## Integration Points
The ABI integrates with libndctl and the papr_scm kernel driver. It maps platform-specific firmware methods into the generic NVDIMM command infrastructure.

## Risks
The envelope size is fixed and documented; struct growth must fit within the max payload or use extension flags. Reserved fields should be zeroed. Packed layout must be preserved. SMART injection is inherently test-oriented and can alter reported health behavior.

## Test/Build Signals
Build signals include clean inclusion with ndctl headers and packed layout checks. Runtime tests should query health, validate extension flags before reading optional fields, check `cmd_status`, and restrict SMART injection tests to controlled environments.
