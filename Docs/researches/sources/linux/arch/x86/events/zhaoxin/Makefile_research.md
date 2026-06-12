# Research: sources/linux/arch/x86/events/zhaoxin/Makefile

## Purpose
This Makefile wires the Zhaoxin PMU backend into the x86 events build.

## Important APIs/Data Structures
- `obj-y += core.o` is the only rule; it unconditionally builds the Zhaoxin core PMU implementation into the containing object set.

## Control Flow
- During Kbuild evaluation, `core.o` is added to the built-in objects for this directory.

## Dependencies
- Depends on the parent x86 events Kbuild logic to descend into this directory.

## Integration Points
- Directly selects `sources/linux/arch/x86/events/zhaoxin/core.c` as the implementation unit for Zhaoxin PMU support.

## Risks
- There is no local config guard here, so feature gating must happen in the C implementation at runtime or in parent-level directory selection.

## Test/Build Signals
- Build success means `core.c` compiles and links into the x86 perf subsystem.
- Runtime support still depends on `zhaoxin_pmu_init()` recognizing the CPU family/model.
