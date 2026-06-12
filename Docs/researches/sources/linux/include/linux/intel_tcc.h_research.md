# Research: sources/linux/include/linux/intel_tcc.h

## Purpose
Declares Intel Time Coordinated Computing helpers for querying TCC offset state.

## Important APIs/Data Structures
Exports `intel_tcc_get_offset()` or equivalent TCC query interfaces, depending on configuration, for platform timing/thermal coordination users.

Representative macros/constants: `__INTEL_TCC_H__`.
Representative prototypes/inlines: `int intel_tcc_get_tjmax(int cpu);`; `int intel_tcc_get_offset(int cpu);`; `int intel_tcc_set_offset(int cpu, int offset);`; `int intel_tcc_get_temp(int cpu, int *temp, bool pkg);`; `u32 intel_tcc_get_offset_mask(void);`.

## Control Flow
Callers query the platform-provided TCC offset and adapt behavior to configured timing/temperature constraints.

## Dependencies
- Direct includes: `linux/types.h`.

## Integration Points
Used by Intel platform drivers that need TCC information from firmware or CPU/platform registers.

## Risks
Availability is platform/configuration dependent; callers must handle unsupported returns or absent data.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
