# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn20/dcn20_hubbub.h

## Purpose
Declares the DCN2.0 hubbub object, register/mask lists, VMID state, and public APIs for VM context, DCHUB system context, DCC capability, watermarks, and state readback.

## Important APIs and Data Structures
- `struct dcn20_hubbub` embeds `struct hubbub`, register metadata, watermark cache, VMID array, detile/compression buffer sizing, and policy flags.
- `HUBBUB_REG_LIST_DCN20_COMMON()` and `HUBBUB_REG_LIST_DCN20()` add DCN VM aperture/fault registers to common hubbub registers.
- `HUBBUB_MASK_SH_LIST_DCN20()` adds global timer refdiv and VM fault/aperture field metadata.
- API prototypes include `hubbub2_construct()`, DCC helpers, VM/system context initializers, DCHUB update, reference frequency readback, watermark readback, and state readback.

## Control Flow
The header has no executable logic. It defines the object shape used by DCN2.0 and later hubbub implementations, plus macro expansions used in ASIC register tables.

## Dependencies
It includes DCN1 hubbub definitions and `dcn20_vmid.h`. It relies on `struct dcn_hubbub_phys_addr_config`, `struct dcn_hubbub_virt_addr_config`, and DCC/watermark types from shared Display Core headers.

## Integration Points
DCN2.0, DCN2.01, DCN2.1, and DCN3.0 implementations reuse this object layout. Resource files consume its register-list macros and constructors.

## Risks
The VMID array is fixed at 16 entries, so callers must respect returned VMID counts. Later generations extending the struct must ensure existing constructors initialize all fields needed by their function tables.

## Test and Build Signals
Compile-time signals include successful register table expansion and VMID type resolution. Runtime validation comes from VM initialization, DCC capability queries, and hubbub function-table use on DCN2+ hardware.
