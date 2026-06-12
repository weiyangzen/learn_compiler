# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_aca.h

## Purpose
`amdgpu_aca.h` defines the Accelerator Check Architecture public types, bitfield helpers, error classifications, callback interfaces, and exported functions used by ACA, RAS blocks, and SMU-specific implementations.

## Important APIs/Data Structures
- Register field macros decode STATUS, IPID, MISC0, and SYND values from ACA bank registers.
- `enum aca_reg_idx` defines register array indices in `struct aca_bank`.
- `enum aca_hwip_type`, `enum aca_error_type`, and `enum aca_smu_type` classify source IPs and error categories.
- `struct aca_bank` carries SMU error type, ACA error type, and up to `ACA_MAX_REGS_COUNT` 64-bit registers.
- `struct aca_handle` represents a registered RAS/ACA consumer and stores callbacks, sysfs attributes, masks, and cached errors.
- `struct aca_bank_ops` lets a hardware block validate and parse banks.
- `struct aca_smu_funcs` lets SMU code expose valid bank counts, bank reads, debug mode, and error-code parsing.
- `struct amdgpu_aca` is embedded in `struct amdgpu_device`.

## Control Flow
The header has no executable control flow, but it defines the callback contracts used by `amdgpu_aca.c`: SMU functions enumerate banks, registered handle operations validate and parse them, and exported ACA functions manage handles and query error data.

## Dependencies
The header includes Linux list support and forward-declares RAS query/stat structures. It expects users to have access to `struct amdgpu_device`, device attributes, mutexes, atomics, and debugfs dentries through surrounding AMDGPU and kernel headers.

## Integration Points
RAS block implementations use `amdgpu_aca_add_handle()` with `struct aca_info` and `struct aca_bank_ops` to participate in ACA dispatch. SMU code calls `amdgpu_aca_set_smu_funcs()` to supply firmware accessors. Query paths call `amdgpu_aca_get_error_data()` to populate RAS error data.

## Risks
- Bitfield macros encode hardware contracts; wrong bit ranges would corrupt all error classification.
- The typo `ACA_BANK_ERR_IS_DEFFERED` is API surface and should not be casually renamed without updating users.
- `ACA_HWIP_TYPE_UNKNOW` and negative enum values require signed handling.
- The fixed `ACA_MAX_REGS_COUNT` must remain large enough for every index in `enum aca_reg_idx`.

## Test/Build Signals
Compile coverage should include ACA users and SMU implementations that fill `struct aca_smu_funcs`. Runtime signals include correct decode of socket/die/hardware IDs from IPID, expected filtering by error masks, and stable sysfs/debugfs ACA interfaces.
