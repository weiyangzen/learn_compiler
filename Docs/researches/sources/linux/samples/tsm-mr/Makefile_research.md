# Research: sources/linux/samples/tsm-mr/Makefile

## Purpose
Build the TSM measurement register sample module.

## Important APIs/Data Structures
Maps `CONFIG_SAMPLE_TSM_MR` to `tsm_mr_sample.o`.

## Control Flow
Kbuild compiles the sample object when the config symbol is enabled.

## Dependencies
Depends on the TSM MR framework and sample Kconfig selection.

## Integration Points
Connects the sample source to the kernel module build.

## Risks
The Makefile itself does not express crypto or TSM dependencies.

## Test/Build Signals
Successful build emits `tsm_mr_sample.o` or a module.
