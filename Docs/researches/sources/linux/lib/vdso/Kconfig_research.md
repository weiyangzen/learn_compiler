# Research: sources/linux/lib/vdso/Kconfig

## Purpose
This Kconfig fragment declares generic vDSO feature switches for architectures that opt into shared vDSO support.

## Important APIs/Data Structures
The symbols are `HAVE_GENERIC_VDSO`, `GENERIC_GETTIMEOFDAY`, `GENERIC_VDSO_OVERFLOW_PROTECT`, and `VDSO_GETRANDOM`. `HAVE_GENERIC_VDSO` gates the other options.

## Control Flow
There is no runtime control flow. The config hierarchy exposes generic gettimeofday support, optional multiplication overflow protection in vDSO time getters, and vDSO getrandom support only when an architecture selects `HAVE_GENERIC_VDSO`.

## Dependencies
The fragment depends on architecture Kconfig files selecting these symbols. The help text notes that architectures enabling generic gettimeofday must provide fallback implementations.

## Integration Points
The symbols drive builds of `datastore.o`, generic vDSO gettimeofday code, generic vDSO getrandom code, and hot-path overflow behavior in `gettimeofday.c`.

## Risks
Selecting generic vDSO features without the required architecture hooks or fallback routines will fail the build. Enabling overflow protection trades a hot-path conditional for safer cycle multiplication.

## Test/Build Signals
Configuration and build success are the primary signals: selected architectures must compile the corresponding vDSO objects and provide all required asm/vdso hooks.
