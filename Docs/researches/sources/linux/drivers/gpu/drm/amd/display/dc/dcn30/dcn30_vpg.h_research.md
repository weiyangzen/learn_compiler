# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_vpg.h

## Purpose
This header defines the DCN 3.0 VPG hardware wrapper: register lists, shift/mask field lists, the concrete `dcn30_vpg` structure, and exported constructor/update prototypes.

## Important APIs/Data Structures
`struct dcn30_vpg_registers` lists the five VPG registers used for generic packet status, access, data, and update control. `struct dcn30_vpg_shift` and `struct dcn30_vpg_mask` are generated from `VPG_DCN3_REG_FIELD_LIST`. `struct dcn30_vpg` embeds `struct vpg base` and holds register metadata pointers. `DCN30_VPG_FROM_VPG` converts the generic base pointer back to the concrete type.

## Control Flow
The header has no runtime control flow. Its macros expand into register initialization tables and field metadata consumed by generated resource code and the C implementation.

## Dependencies
It includes `vpg.h` for the base type and public VPG interface. It depends on external register-list macros such as `SRI` and `SE_SF` supplied by AMD Display Core register-generation headers.

## Integration Points
Resource construction code can use `VPG_DCN3_REG_LIST` and `DCN3_VPG_MASK_SH_LIST` to instantiate per-instance register data. `vpg3_construct` and `vpg3_update_generic_info_packet` are consumed by DCN30 and reused by compatible later VPG implementations.

## Risks
The field list is long and position-sensitive: a missing field in the shift or mask table breaks register programming at runtime without type-level protection. The header exposes packet update support for indexes 0 through 14 through individual fields, so hardware variants with fewer packets need careful table matching.

## Test/Build Signals
Build failures surface as missing register symbols, missing field names, or mismatched struct definitions. Functional signals are generic info packets being programmed on all supported packet slots and no undefined register accesses on the target ASIC.
