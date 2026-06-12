# Research: sources/linux/arch/x86/include/asm/Kbuild

## Purpose
This Kbuild fragment declares generated and generic-exported x86 asm headers.

## Important APIs/Data Structures
- `generated-y` lists architecture-generated headers such as syscall tables, Xen hypercalls, ORC hash data, and CPU feature masks.
- `generic-y` lists generic headers re-exported through the x86 asm include tree.

## Control Flow
- Kbuild uses these lists to produce generated headers and to install or expose generic wrappers in the architecture include directory.

## Dependencies
- Relies on the corresponding generation rules elsewhere in the x86 build system.

## Integration Points
- Affects the include surface available to both in-tree code and exported header consumers.

## Risks
- Missing entries can break generated-header availability; extra entries can create stale or conflicting include surfaces.

## Test/Build Signals
- Full-kernel builds that include generated syscall headers and cpufeature masks are the key signal.
