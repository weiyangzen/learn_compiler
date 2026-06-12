# Research: sources/linux/drivers/accel/habanalabs/gaudi/Makefile

## Purpose
This Makefile fragment defines the object files that make up the Gaudi-specific portion of the HabanaLabs driver.

## Important APIs and Data Structures
- `HL_GAUDI_FILES := gaudi/gaudi.o gaudi/gaudi_security.o gaudi/gaudi_coresight.o`
- This is a build-time object list, not a runtime API.

## Control Flow
- There is no runtime control flow. During kernel build, this variable contributes the Gaudi-specific compilation units that must be aggregated by higher-level kbuild logic.

## Dependencies
- Depends on the existence and successful compilation of:
  - `gaudi/gaudi.c` into `gaudi/gaudi.o`
  - `gaudi/gaudi_security.c` into `gaudi/gaudi_security.o`
  - `gaudi/gaudi_coresight.c` into `gaudi/gaudi_coresight.o`
- Depends on parent Makefiles including `HL_GAUDI_FILES` in the final object list.

## Integration Points
- This fragment is the build-time integration point for Gaudi ASIC support.
- It links Gaudi core logic, Gaudi security handling, and Gaudi Coresight support into the overall HabanaLabs module.

## Risks
- The object list is hand-maintained. Any future Gaudi source split, rename, or added mandatory component requires synchronized edits here.
- Because the file is only a variable assignment, omissions are easy to miss until link time or until a feature silently stops being built.

## Test/Build Signals
- The primary validation signal is that a kernel build for HabanaLabs includes all three Gaudi objects and links successfully.
- There are no direct runtime tests in this file; correctness is entirely reflected in kbuild composition.
