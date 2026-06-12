# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.h

## Purpose
`amdgpu_mca.h` defines the MCA/RAS data model and public APIs. It provides bitfield macros for MCA registers, enumerations for MCA IPs and error types, bank entry/list/cache structures, SMU callback contracts, and RAS initialization/logging/debugfs declarations.

## Important APIs/Data Structures
- `MCA_REG__STATUS__*` and related macros extract MCA status, misc, and syndrome fields.
- `enum amdgpu_mca_ip` names MCA-originating IPs such as PSP, SDMA, GC, SMU, UMC, and PCS_XGMI.
- `enum amdgpu_mca_error_type` distinguishes UE, CE, and DE.
- `struct mca_bank_entry` stores index, type, IP, socket/AID/HWID metadata, and up to 16 registers.
- `struct mca_bank_set`, `mca_bank_node`, and `mca_bank_cache` manage entry lists.
- `struct amdgpu_mca_smu_funcs` is the SMU callback table for debug mode, valid count, entry retrieval, and count parsing.
- `struct amdgpu_mca` aggregates MP0/MP1/MPIO RAS state, callback table, caches, and UE update flag.

## Control Flow
The header defines the data passed among SMU, RAS, and debugfs code. SMU-specific implementations provide callbacks, MCA code gathers entries into sets, and RAS code consumes parsed error counts through the declared APIs.

## Dependencies
It includes `amdgpu_ras.h` for RAS block objects, common RAS interfaces, error data, and query context. It also assumes AMDGPU core types, list heads, mutexes, atomics, and fixed-width integer types from surrounding includes.

## Integration Points
MCA structures live in `adev->mca`. RAS sub-blocks for MP0, MP1, and MPIO use `amdgpu_mca_ras`. SMU code installs `amdgpu_mca_smu_funcs`. Debugfs and RAS query paths use the exported log/debug APIs.

## Risks
`AMDGPU_MCA_IP_UNKNOW` appears misspelled but is part of the enum contract. Cache sizing by `AMDGPU_MCA_ERROR_TYPE_DE` means DE is a type marker, not a cache index. Register index constants are sparse, so code must use named indices rather than assuming packed order.

## Test/Build Signals
Build signals include SMU callback signature mismatches and RAS type changes. Runtime validation should cover field extraction macros, per-IP metadata propagation, CE/UE/DE classification, unsupported callback handling, and cache/list lifetime.
