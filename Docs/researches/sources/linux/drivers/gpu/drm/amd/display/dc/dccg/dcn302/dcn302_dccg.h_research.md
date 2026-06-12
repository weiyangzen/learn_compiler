# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn302/dcn302_dccg.h

## Purpose

`dcn302_dccg.h` defines the incremental DCCG register and mask additions for DCN3.02 hardware.

## Important APIs/Data Structures

- `DCCG_REG_LIST_DCN3_02()` includes the common DCN base register list and adds `DPPCLK` DTO parameter instance 4.
- `DCCG_MASK_SH_LIST_DCN3_02(mask_sh)` includes common DCN base masks and adds DTO enable and double-buffer enable fields for DPPCLK instance 4.

## Control Flow

The header is macro-only. It contributes additional compile-time register metadata for a fifth DPPCLK DTO instance in resource files that target DCN3.02.

## Dependencies

It includes `dcn30/dcn30_dccg.h`, which in turn includes the shared DCN20 DCCG definitions. It relies on common DCCG register macro infrastructure.

## Integration Points

DCN3.02 resource initialization can expand these macros to build the DCCG register tables consumed by shared DCN3/DCN20 DCCG implementation code.

## Risks

- This header only adds instance 4; the surrounding resource table must also include all lower instances through the common base list.
- Missing phase/modulo mask entries for instance-specific fields would break helper assumptions if the hardware requires unique field names.
- Macro-only headers can compile successfully until a resource file actually expands the list.

## Test/Build Signals

Build signals include successful DCN3.02 resource table generation. Runtime signals include DTO programming for DPPCLK instance 4 on hardware configurations that use the fifth pipe.
