# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/priv.h

## Purpose
Defines the private PMU subsystem contract: function tables, firmware-interface descriptors, falcon/ACR hooks, and constructors used by chip-specific PMU files.

## Important APIs and Data Structures
- Macros/constants: `__NVKM_PMU_PRIV_H__`, `nvkm_pmu`.
- Struct types referenced or declared: `nvkm_pmu`, `nvkm_acr_lsfw`, `nvkm_pmu_func`, `nvkm_falcon_func`, `nvkm_falcon`, `nvkm_acr`, `nvkm_pmu_fwif`, `nvkm_acr_lsf_func`, `nvkm_device`.
- Function declarations/entry contracts are provided through the private subsystem header text.

## Control Flow
- This header is primarily a compile-time contract: included C files consume the function-table types, helper declarations, macros, and register constants it defines.
- There is no runtime branch body here; control flow is indirect through callbacks or constants declared in the header.

## Dependencies
- Includes visible in this file: `subdev/pmu.h`, `subdev/pmu/fuc/os.h`.
- Depends on Nouveau PMU/falcon/ACR contracts visible through local includes and the `nvkm_pmu_fwif`/`nvkm_pmu_func` tables.

## Integration Points
- Integrates as a Nouveau PMU subdevice implementation selected by chip-specific constructor symbols.
- Connects PMU firmware/falcon operations to broader GPU initialization, power management, and secure-boot/ACR flows.

## Risks
- PMU code is firmware- and register-order sensitive; an incorrect callback table, falcon binding, or ACR step can prevent firmware boot or power-management features.
- Message/script paths require exact command ordering and reply handling; failures can look like timeouts rather than obvious build errors.

## Test and Build Signals
- Build signal is successful compilation of all listed source files that include or rely on this private contract.
- Interface signal is that callback-table initializers still match the declared structure fields.
