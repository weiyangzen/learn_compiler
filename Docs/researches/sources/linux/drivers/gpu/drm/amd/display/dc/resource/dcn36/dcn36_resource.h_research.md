# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.h

## Purpose

This header exposes the DCN 3.6 resource-pool factory and a DCN36 hardware-sequencer register-list macro. It is the public interface for code that needs to instantiate a DCN36 resource pool or build DCN36 HWSEQ register structures.

## Important APIs and Data Structures

`struct dcn36_resource_pool` embeds `struct resource_pool base`, matching the common Display Core resource-pool polymorphism pattern. `TO_DCN36_RES_POOL(pool)` recovers the containing DCN36 pool from a base pointer. `dcn36_create_resource_pool()` is the factory used by ASIC initialization code.

The header declares external DML data objects `dcn3_6_ip` and `dcn3_6_soc`. `HWSEQ_DCN36_REG_LIST()` is a macro list of register descriptors used by HWSEQ register initialization. It includes global timer, host VM control, DIO memory power control, ODM/MMHUBBUB/DCCG gates, DCFCLK, global memory power request control, OTG pixel-rate and PHYPLL pixel-rate controls for four instances, time-base divisors, display clock frequency change control, timeout disable registers, CRC controls, power-gate config/status registers for domains 0-3 and 16-19, DC IP request control, audio DTO/gating, HPO top control, and DMU clock control.

## Control Flow

There is no runtime code in the header. The factory declaration is called by DC initialization code. The HWSEQ macro is expanded by DCN36 resource implementation code when initializing `struct dce_hwseq_registers`, allowing a compact source definition of a large register table.

## Dependencies

The header includes `core_types.h` for resource-pool and DC type definitions. The HWSEQ macro depends on register construction macros such as `SR()` and `SRII()` being defined at the expansion site, which is why it is a list macro rather than standalone data.

## Integration Points

`dcn36_create_resource_pool()` integrates with AMDGPU Display Core ASIC dispatch. The DML extern declarations connect DCN36 to bandwidth modeling. `HWSEQ_DCN36_REG_LIST()` integrates with the HWSEQ constructor in `dcn36_resource.c`, where local register-address macros bind symbolic register names to generated offset tables.

## Risks

The HWSEQ macro is sensitive to expansion context: missing or incompatible `SR`/`SRII` definitions will fail compilation or produce wrong register descriptors. Register-list omissions can break power, timing, CRC, timeout, HPO, or clock-control sequencing. As with other resource headers, the downcast macro must only be used for pools actually allocated as `struct dcn36_resource_pool`.

## Test and Build Signals

Build signals include successful macro expansion in `dcn36_resource.c`, correct linkage of `dcn36_create_resource_pool()`, and resolution of `dcn3_6_ip`/`dcn3_6_soc`. Runtime signals are successful HWSEQ register programming during display initialization, stable power-gate and clock-control behavior, and correct teardown through the installed resource callbacks.
