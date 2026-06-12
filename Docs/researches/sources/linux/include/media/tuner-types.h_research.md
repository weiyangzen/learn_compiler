# Research: sources/linux/include/media/tuner-types.h

## Purpose
Defines data structures describing analog/digital tuner frequency ranges, setup parameters, and the global tuner type table.

## Important APIs/Data Structures
- enum param_type distinguishes radio, PAL, SECAM, NTSC, and digital parameter sets.
- struct tuner_range defines frequency limit and programming bytes for simple tuners.
- struct tuner_params contains standard-specific flags for TDA9887-like behavior, TOP values, IF frequency, and range table.
- struct tunertype names a tuner, points to parameter arrays, and supplies min/max/stepsize/init/sleep data.
- extern tuners[] and tuner_count expose the compiled tuner database.

## Control Flow
Tuner-core code selects a tunertype, then the parameter set for the active standard/mode, chooses a range by requested frequency, and writes the configured bytes/flags to hardware.

## Dependencies
- linux integer types are expected from kernel context.

## Integration Points
- Used by tuner-simple and related analog tuner drivers as the shared device database.
- Complements tuner.h IDs and setup structures.

## Risks
- Frequency units differ for TV and radio according to V4L2_TUNER_CAP_LOW.
- Many bitfields model legacy board quirks; copying params between tuners can degrade reception.
- Range arrays and count must stay consistent.

## Test/Build Signals
Build tuner drivers and validate table lookup, standard-specific parameter selection, band switching, IF/TOP behavior, and radio versus TV frequency tuning.
