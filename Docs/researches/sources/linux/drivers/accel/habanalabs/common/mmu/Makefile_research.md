# Research: sources/linux/drivers/accel/habanalabs/common/mmu/Makefile

## Purpose
This Makefile fragment defines the common MMU object list used by the Habanalabs driver build. It is not runtime code; its purpose is to assemble the MMU implementation units that the larger driver make logic can include.

## Important APIs and data structures
The only exported build variable here is:

`HL_COMMON_MMU_FILES := common/mmu/mmu.o common/mmu/mmu_v1.o common/mmu/mmu_v2.o common/mmu/mmu_v2_hr.o`

That variable is effectively the API of this file. It declares that the common MMU subsystem is composed of a generic layer plus multiple versioned implementations.

## Control flow
The control flow is purely build-time. Other make logic is expected to consume `HL_COMMON_MMU_FILES` when constructing the full list of objects for the Habanalabs driver. There is no conditional logic inside this file; it always lists the same four object files.

## Dependencies
This fragment depends on the existence of the four listed object targets and on a higher-level Kbuild/Makefile that references `HL_COMMON_MMU_FILES`.

The naming strongly implies versioned MMU backends (`mmu_v1`, `mmu_v2`, `mmu_v2_hr`) layered under a shared `mmu.o`, but that interpretation comes from the object names rather than logic in this file.

## Integration points
The file integrates the MMU subsystem into the driver build. Its consumers are other Makefiles/Kbuild rules, not C code.

Within the provided subset, it complements `memory.c`, which calls MMU helpers that would be expected to come from the object files listed here.

## Risks
Because the file is only a variable definition, the main risks are build-integration issues: missing object files, stale names after refactors, or higher-level make logic failing to include the variable.

Since there is no conditional selection here, any platform-specific MMU object exclusion has to happen elsewhere. If not, unsupported MMU variants could still be compiled or linked.

## Test and build signals
The relevant signal for this file is build success. If one of the listed object files is missing or incompatible with the rest of the driver, failures will show up at compile or link time rather than runtime.

A practical verification point is that MMU-dependent code such as `memory.c` resolves its helper symbols when the full driver is built.
