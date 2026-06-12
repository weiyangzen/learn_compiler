# Research: sources/linux/arch/arm/mach-shmobile/setup-emev2.c

## Purpose
This file registers the flattened-device-tree machine descriptor for Emma Mobile EV2. It binds the EV2 compatible string to the shared Renesas early/late init helpers and the EV2-specific SMP backend.

## Important APIs/Data Structures
The main data are `emev2_boards_compat_dt[]` and the `DT_MACHINE_START(EMEV2_DT, ...)` descriptor. The descriptor assigns `.smp = smp_ops(emev2_smp_ops)`, `.init_early = shmobile_init_delay`, and `.init_late = shmobile_init_late`.

## Control Flow
There is no procedural body beyond descriptor registration. At boot, ARM machine matching compares DT compatibles, and a match on `"renesas,emev2"` activates the descriptor and thereby the chosen init callbacks and SMP operations.

## Dependencies
It depends on `common.h` for shared init helpers and on `emev2.h`/`smp-emev2.c` for the SMP operations object. It also depends on the ARM machine-descriptor infrastructure.

## Integration Points
This file is the entry point that ties together `timer.c`, `suspend.c`, and `smp-emev2.c` for EV2 systems. Without it, the implementation files exist but would not be selected by DT boot.

## Risks
Risk is low and mostly limited to wrong compatible strings or mismatched SMP hookups. Because the descriptor is minimal, failures tend to present as the machine not matching at all or lacking SMP behavior.

## Test/Build Signals
The main build signal is a successfully linked `DT_MACHINE_START` object. Runtime confirmation is that `"renesas,emev2"` DTBs boot with the expected delay calibration, suspend registration, and SMP behavior.
