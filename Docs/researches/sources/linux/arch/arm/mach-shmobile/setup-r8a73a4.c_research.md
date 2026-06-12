# Research: sources/linux/arch/arm/mach-shmobile/setup-r8a73a4.c

## Purpose
This file registers the machine descriptor for the R8A73A4 SoC using DT matching only. It is a small binding layer from the compatible string to the shared late-init path.

## Important APIs/Data Structures
The relevant data are `r8a73a4_boards_compat_dt[]` and the `DT_MACHINE_START(R8A73A4_DT, ...)` descriptor. The descriptor only assigns `.init_late = shmobile_init_late` and the DT compatibility list.

## Control Flow
There is no local procedural code. DT matching on `"renesas,r8a73a4"` selects this descriptor, and the only custom action is late installation of shared suspend support.

## Dependencies
It depends on `common.h` and the ARM machine-descriptor infrastructure. Any extra early initialization for this SoC must come from generic subsystems or files outside this subset.

## Integration Points
This descriptor is the registration point that makes the shared mach-shmobile late init available to R8A73A4 systems. It is intentionally slimmer than descriptors that need custom IRQ or SMP setup.

## Risks
Because it is sparse, the main risk is omission: if R8A73A4 later needs early timer or IRQ tweaks, this descriptor would not provide them. Otherwise the file is low-risk.

## Test/Build Signals
Build signals are successful descriptor registration. Runtime confirmation is DT match and expected late suspend-op installation on R8A73A4 kernels.
