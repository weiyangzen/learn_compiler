# Research: sources/linux/arch/openrisc/kernel/Makefile.syscalls

## Purpose
Kbuild fragment that points the architecture at its syscall-number table and generated syscall header settings.

## Important APIs/Data Structures
- The file is mostly metadata or declarations rather than a dense implementation unit.

## Control Flow
This file contributes to the build graph rather than runtime execution; its main control flow is the order in which Kbuild or Kconfig evaluates the declarations.

## Dependencies
- Dependencies are the Linux generic subsystem headers included here and the architecture support code that provides the referenced helpers.

## Integration Points
- Feeds the generated syscall metadata path into the generic kernel build so syscall headers and dispatch tables stay aligned.
- Couples the OpenRISC syscall ABI files to the common scripts that emit generated syscall glue.

## Risks
Build files can fail indirectly: a plausible-looking object list or generated-header path change may still compile while removing critical architecture support from the final image.

## Test/Build Signals
The practical signal is whether Kbuild selects the intended objects and generated artifacts for a given configuration and the resulting link succeeds.
