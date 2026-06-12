# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_d.h

## Purpose

`oss_3_0_d.h` is a generated AMD GPU OSS 3.0 register address header. It maps symbolic register names to numeric register offsets for the OSS block and related sub-blocks. Driver code uses these constants to choose which MMIO or indexed register to access; separate mask/shift headers define how to interpret the bits stored at those addresses.

## Important APIs/Data Structures

The API surface is a flat list of `#define` constants:

- `mm*` names are memory-mapped register offsets, such as `mmIH_RB_CNTL`, `mmSRBM_STATUS`, `mmSDMA0_GFX_RB_CNTL`, and `mmHDP_HOST_PATH_CNTL`.
- `ix*` names are indexed/register-indirect offsets, including secure/key/session-style register names such as `ixDH_TEST`, `ixKHFS*`, `ixKSESSION*`, `ixCLIENT*_K*`, and related client data/status entries.

Major offset groups include:

- `mmIH_*` interrupt handler registers for VMID lookup, ring-buffer base/pointers, control/status, DSM matching, doorbell read pointer, virtualization, and level interrupt handling.
- `mmSEM_*` semaphore and mailbox registers plus client configuration and reset/status entries.
- `mmSRBM_*` system register bus manager controls, status, reset, debug, clock gating, interrupts, domain addresses, virtualization controls, and performance counter registers.
- `mmSDMA0_*` and `mmSDMA1_*` registers for two SDMA engines, including global control/status, GFX and RLC ring contexts, indirect-buffer registers, doorbells, VM, preemption, write-back, and mid-command state.
- `mmHDP_*` and `mmHDP_XDP_*` registers for host data path, nonsurface access, flush/P2P BAR controls, status, and debug.

There are no C structs, enums, functions, or inline routines. The numeric values are the data model.

## Control Flow

This file has no runtime control flow. The only compile-time flow is:

1. Enter the `OSS_3_0_D_H` include guard.
2. Define register offset macros in generated order by hardware block.
3. Exit the guard.

Runtime sequencing, such as programming interrupt rings before enabling interrupts or initializing SDMA rings before submitting work, is implemented by consumers that reference these offsets.

## Dependencies

The header has no direct `#include` dependencies and does not require any type definitions. Its practical dependencies are the AMDGPU MMIO/indexed register access helpers and matching field-definition headers, especially OSS 3.0 mask/shift and enum files. The `mm` and `ix` prefixes imply different access paths, so consumers must use the right access helper for the register space.

## Integration Points

This file is part of the AMD ASIC register include set under `drivers/gpu/drm/amd/include/asic_reg/oss`. It integrates with:

- Interrupt setup and service code through the `mmIH_*` offsets.
- Reset, clock, status, and broadcast/instance selection paths through `mmSRBM_*`.
- SDMA engine bring-up and queue management through the large `mmSDMA0_*` and `mmSDMA1_*` ranges.
- Host-memory visibility, flushing, and P2P/BAR behavior through `mmHDP_*` and `mmHDP_XDP_*`.
- Virtualization/SRIOV flows through `mmIH_VF_*`, `mmSEM_VF_*`, and `mmSRBM_VF_*` style registers.

The address constants are normally combined with field macros from a compatible shift/mask header when writing bitfields, or with generated register tables in AMDGPU ASIC-specific initialization code.

## Risks

The main risk is address-map mismatch. This is an OSS 3.0 address file, so using it with a different ASIC revision's mask/shift file can produce valid C that targets the wrong register or interprets a register incorrectly. Another risk is confusing `mm*` and `ix*` spaces; the values are both numeric constants but are not necessarily accessed through the same path. The duplicated SDMA0/SDMA1 register sets also create copy/paste risk when code is supposed to address a specific engine. Since the file is generated hardware documentation, manual renaming, sorting, or deduplication could break consumers that expect exact symbol names.

## Test/Build Signals

Relevant signals are mostly integration and compile checks:

- AMDGPU code that includes the header should compile without missing register symbols or macro redefinition conflicts.
- Register access call sites should pair `mm*` offsets with MMIO helpers and `ix*` offsets with indexed helpers.
- ASIC initialization, interrupt handling, SDMA ring tests, reset paths, and suspend/resume are the runtime areas most likely to reveal bad offsets.
- Static review can verify that this file remains macro-only, has the correct `OSS_3_0_D_H` guard, and is paired with compatible OSS 3.0 field definitions.
- For this work item, the report creation itself should be checked by confirming exactly one markdown report exists for this source path and no checklist file was modified.
