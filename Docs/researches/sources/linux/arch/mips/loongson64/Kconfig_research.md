# Research: sources/linux/arch/mips/loongson64/Kconfig

## Purpose
- Adds the optional RS780/SBX00 HPET timer configuration for Loongson64 kernels.

## Important APIs/Data Structures
- Config symbol `RS780_HPET` is a boolean that selects `MIPS_EXTERNAL_TIMER`, depends on `MACH_LOONGSON64`, and is marked `BROKEN`.

## Control Flow
- The option only appears under `if MACH_LOONGSON64`; selecting it changes both build composition and runtime timer source selection.

## Dependencies
- Depends explicitly on the Loongson64 machine type and the generic MIPS external timer framework.

## Integration Points
- Controls whether `loongson64/hpet.c` is compiled and whether `time.c` can call `setup_hpet_timer()`.

## Risks
- The help text already warns that the driver performs dangerous hacks and should only be enabled on RS780E systems.

## Test/Build Signals
- A valid signal is that HPET-related objects only build when the option is enabled; runtime validation requires the external timer to replace the default source safely.
