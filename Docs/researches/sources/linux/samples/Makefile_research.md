# Research: sources/linux/samples/Makefile

## Purpose
Maps sample Kconfig symbols to the sample subdirectories and module/user-program build entries used by kbuild.

## Important APIs/Data Structures
Uses kbuild variables `subdir-*` for user-space sample directories and `obj-*` for kernel module/sample directories. Entries correspond to `CONFIG_SAMPLE_*`, `CONFIG_VIDEO_PCI_SKELETON`, `CONFIG_SAMPLES_RUST`, and DAMON sample configs.

## Control Flow
During a kernel build, enabled config symbols append their directories to the recursive build. User-space-only samples use `subdir-*`, while module or kernel object samples use `obj-*`. VFIO mediated-device samples are always traversed via `obj-y`.

## Dependencies
Depends on configuration symbols from `samples/Kconfig` and other subsystem Kconfigs. It relies on each child directory's local Makefile to define concrete objects or user programs.

## Integration Points
This is the bridge between Kconfig selection and actual sample compilation. It integrates with top-level kbuild when `samples/` is built.

## Risks
Mismatch between Kconfig symbols and Makefile entries causes selected samples not to build. Using `obj-*` versus `subdir-*` incorrectly can build user tools in the wrong mode or omit module metadata.

## Test/Build Signals
Run targeted sample builds with selected configs and confirm expected subdirectories are entered. `make samples/` and configuration matrix builds catch stale entries.
