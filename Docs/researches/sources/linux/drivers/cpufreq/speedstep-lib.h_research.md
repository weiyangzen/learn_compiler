# Research: sources/linux/drivers/cpufreq/speedstep-lib.h

## Purpose
This header defines the shared contract between the legacy Intel SpeedStep library and its chipset/firmware-specific CPUFreq drivers.

## Important APIs/Data Structures
- `enum speedstep_processor` names the supported legacy processor classes and also encodes a few read-only-but-not-auto-detected CPU types.
- `SPEEDSTEP_HIGH` and `SPEEDSTEP_LOW` define the binary performance-state selectors used across the legacy drivers.
- Function declarations:
  - `speedstep_detect_processor()`
  - `speedstep_get_frequency()`
  - `speedstep_get_freqs()`

## Control Flow
- Drivers include this header, detect the processor with `speedstep_detect_processor()`, then either read the current frequency or probe both states through `speedstep_get_freqs()`.
- The header itself has no executable logic; it defines the enum values and callback shape that keep the drivers and library synchronized.

## Dependencies
- Depends on the corresponding implementation in `speedstep-lib.c`.
- Used by `speedstep-ich.c` and `speedstep-smi.c`; it also conceptually describes the shared model for related SpeedStep code.

## Integration Points
- Serves as the narrow ABI between hardware-control drivers and the shared probing library.
- The `set_state(unsigned int state)` callback type lets platform drivers inject their own transition mechanism while reusing common probing code.

## Risks
- Enum values are part of an implicit cross-file protocol; adding or reordering entries would break library/driver coordination.
- The API assumes only two performance states, which constrains reuse to first-generation SpeedStep style hardware.

## Test/Build Signals
- Build signal is simple inclusion by the legacy SpeedStep drivers.
- Consistency signal is that the enum and prototypes remain aligned with the exported symbols in `speedstep-lib.c`.
