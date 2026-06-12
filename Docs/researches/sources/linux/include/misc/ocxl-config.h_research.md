# Research: sources/linux/include/misc/ocxl-config.h

## Purpose
This header lists OpenCAPI 3.0 PCI configuration-space constants used to discover and configure OpenCAPI DVSEC capabilities. It is a definitions-only companion to the broader OCXL kernel API.

## Important APIs and Data Structures
There are no functions or structures. The important definitions are DVSEC extended capability id, common vendor/id offsets, Transaction Layer DVSEC ids and offsets, Function DVSEC offsets, AFU information and AFU control DVSEC offsets, and vendor-specific configuration/version/reset offsets.

## Control Flow
OCXL configuration code scans PCI extended capabilities for DVSEC entries, compares DVSEC ids against constants such as `OCXL_DVSEC_TL_ID`, `OCXL_DVSEC_FUNC_ID`, `OCXL_DVSEC_AFU_INFO_ID`, and `OCXL_DVSEC_AFU_CTRL_ID`, then reads or writes offsets defined in this header to configure PASID, actag, AFU enable state, link rates, and vendor reset/version information.

## Dependencies
This header has no includes and depends only on the OpenCAPI 3.0 layout encoded in constants. Consumers provide PCI config-space access and endian handling.

## Integration Points
It integrates with `ocxl.h` configuration helpers such as `ocxl_config_read_afu()`, `ocxl_config_set_afu_pasid()`, and `ocxl_config_set_TL()` by standardizing the offsets they use. It also supports lower-level PCI probing code that needs to parse OCXL DVSECs.

## Risks
Incorrect constants would cause reads or writes to the wrong PCI config offsets, potentially misconfiguring AFUs or transaction-layer state. The constants are spec-version-specific, so future OpenCAPI layout changes may require new definitions rather than silent reuse.

## Test and Build Signals
Build coverage is simple because this is macro-only. Runtime signals come from OCXL probe/configuration paths correctly finding DVSECs, reading function/AFU metadata, enabling/disabling AFUs, setting PASID/actag ranges, and negotiating transaction-layer settings on real or emulated OpenCAPI devices.
