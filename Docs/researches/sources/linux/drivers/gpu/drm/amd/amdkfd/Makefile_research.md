# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/Makefile

## Purpose

This Makefile defines the AMDKFD object set that is linked into AMDGPU's KFD support. It lists core KFD modules, per-generation queue and interrupt managers, event handling, topology/debug components, and conditional objects for debugfs and SVM.

## Important APIs/Data Structures

- `AMDKFD_FILES` is the central object list, using `$(AMDKFD_PATH)` as the directory prefix.
- Core objects include module/device/chardev/topology/doorbell/process/queue/pMQD/device queue manager/interrupt/event/debug support.
- Generation-specific objects include CIK, VI, v9, v10, v11, v12, and v12.1 MQD and device-queue-manager files.
- Interrupt processing includes `cik_event_interrupt.o` plus v9, v10, v11, and v12.1 interrupt process objects.
- `CONFIG_DEBUG_FS` conditionally adds `kfd_debugfs.o`.
- `CONFIG_HSA_AMD_SVM` conditionally adds `kfd_svm.o` and `kfd_migrate.o`.

## Control Flow

- Kbuild evaluates the static `AMDKFD_FILES` assignment first.
- If debugfs is configured, the debugfs object is appended.
- If SVM is configured, SVM and migration objects are appended.
- The file itself does not declare a final module target; it contributes a variable expected to be consumed by the surrounding AMDGPU build.

## Dependencies

- Requires `AMDKFD_PATH` to be defined by the including build context.
- Conditional sections depend on `CONFIG_DEBUG_FS` and `CONFIG_HSA_AMD_SVM`.
- Object names correspond to source files in the AMDKFD directory and generation-specific support code.

## Integration Points

- The surrounding AMDGPU make system consumes `AMDKFD_FILES` when KFD support is enabled.
- The Kconfig options in `Kconfig` determine whether the SVM and debugfs additions are present.
- `cik_event_interrupt.o` links the CIK interrupt class defined in `cik_event_interrupt.c`.
- Build inclusion of per-generation managers allows runtime device discovery to select the correct KFD backend for each ASIC family.

## Risks

- Removing or renaming an object here can silently drop an architecture generation or feature even if the source still exists.
- Adding a source file without updating `AMDKFD_FILES` leaves it unbuilt.
- Conditional object inclusion must match Kconfig dependencies; otherwise symbols may be missing when a feature is enabled.
- The list mixes core, generation-specific, and optional pieces, so conflicts are easy during large refactors.

## Test/Build Signals

- Build signal: with `HSA_AMD` enabled, all listed objects should compile and link into the AMDGPU/KFD build.
- Debugfs signal: enabling `CONFIG_DEBUG_FS` should add `kfd_debugfs.o`.
- SVM signal: enabling `CONFIG_HSA_AMD_SVM` should add `kfd_svm.o` and `kfd_migrate.o`.
- Link signal: generation-specific exported symbols referenced by KFD device discovery should resolve from the corresponding objects.
