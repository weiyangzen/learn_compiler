# Research: sources/linux/drivers/media/tuners/tuner-types.c

## Purpose
Defines the static tuner type database consumed by `tuner-simple.c` and other tuner-core paths. It maps tuner IDs to names, per-standard parameter arrays, band ranges, control bytes, optional init/sleep data, frequency limits, and step sizes.

## Important APIs/Data Structures
The main exported symbols are `const struct tunertype tuners[]` and `unsigned const int tuner_count`. The file defines many `struct tuner_range` arrays and `struct tuner_params` arrays for PAL, NTSC, SECAM, radio, and digital modes. Small AGC init arrays such as `tua603x_agc103` and `tua603x_agc112` are referenced by selected tuners.

## Control Flow
This is data-driven rather than procedural. `tuner-simple.c` indexes `tuners[type]`, selects a `tuner_params` entry for the requested mode or standard, finds the first range whose limit covers the requested frequency, and uses the associated `config` and `cb` bytes for I2C programming.

## Dependencies
Includes Linux I2C/module headers and media `tuner.h` / `tuner-types.h` definitions for tuner IDs, parameter structures, and flags.

## Integration Points
The database is the compatibility layer between card-level tuner IDs and the generic simple tuner implementation. Some entries name drivers implemented elsewhere, such as TEA5761/TEA5767, XC2028, XC4000, XC5000, TDA9887, and Si2157.

## Risks
Most values are hardware constants with little local validation. A wrong range limit, IF value, control byte, or step size can break only a specific tuner model. Comments note duplicate data and future cleanup, so accidental "deduplication" could change behavior.

## Test/Build Signals
Build confirms all tuner ID designators and structure fields match headers. Runtime validation comes from model-specific attach logs and successful analog/radio/digital tuning for affected tuner IDs, especially entries with `initdata`, `sleepdata`, or nonzero `stepsize`.
