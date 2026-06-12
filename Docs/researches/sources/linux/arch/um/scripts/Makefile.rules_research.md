# Research: sources/linux/arch/um/scripts/Makefile.rules

## Purpose
- Defines shared build rules for UML user-mode objects, dependency flags, and profiling suppression.

## Important APIs/Data Structures
- Build-facing assignments: `USER_OBJS += $(filter %_user.o,$(obj-y) $(USER_SINGLE_OBJS))`, `USER_OBJS := $(foreach file,$(USER_OBJS),$(obj)/$(file))`, `UNPROFILE_OBJS := $(foreach file,$(UNPROFILE_OBJS),$(obj)/$(file))`.

## Control Flow
- The rules derive `USER_OBJS` from directory-local object lists, then specialize dependency and profiling flags separately for normal and unprofiled user-mode objects.

## Dependencies
- Its dependencies are other Kbuild variables and the included shared UML make rules rather than runtime libraries.

## Integration Points
- Integration happens through the build graph: other make fragments consume these assignments to decide object compilation and special flags.

## Risks
- A small-looking build-script or linker-script edit can silently affect many unrelated objects because the scope is architectural rather than local.

## Test/Build Signals
- Primary validation is successful compilation and linkage of UML-related targets that consume this file.
