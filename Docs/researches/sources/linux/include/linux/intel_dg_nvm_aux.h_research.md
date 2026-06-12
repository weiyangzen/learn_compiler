# Research: sources/linux/include/linux/intel_dg_nvm_aux.h

## Purpose
Defines auxiliary-device platform data for Intel discrete graphics NVM access.

## Important APIs/Data Structures
`struct intel_dg_nvm_region` names a region, and `struct intel_dg_nvm_dev` embeds the `auxiliary_device` plus NVM access flags, BAR resources, and the region table. `INTEL_DG_NVM_REGIONS` fixes the expected number of regions, and `auxiliary_dev_to_intel_dg_nvm_dev()` recovers the container from an auxiliary device pointer.

Structures: `struct intel_dg_nvm_region`, `struct intel_dg_nvm_dev`.
Representative macros/constants: `__INTEL_DG_NVM_AUX_H__`, `INTEL_DG_NVM_REGIONS`, `auxiliary_dev_to_intel_dg_nvm_dev`.

## Control Flow
The parent device creates an auxiliary child with populated resource/platform data; the NVM driver binds and uses those resources to expose or manage nonvolatile memory.

## Dependencies
- Direct includes: `linux/auxiliary_bus.h`, `linux/container_of.h`, `linux/ioport.h`, `linux/types.h`.

## Integration Points
Uses Linux auxiliary bus patterns and Intel graphics/NVM resource ownership.

## Risks
Resource lifetime is owned by the parent. Incorrect `bar`/`bar2` resources, a region table shorter than `INTEL_DG_NVM_REGIONS`, or stale auxiliary-device data can leave the NVM driver accessing invalid MMIO/NVM regions.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
