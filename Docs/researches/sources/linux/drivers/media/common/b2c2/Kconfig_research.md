# Research: sources/linux/drivers/media/common/b2c2/Kconfig

## Purpose
This Kconfig file defines common support for B2C2/Technisat Air/Sky/Cable2PC FlexCop II(b)/III DVB adapters.

## Important APIs/Data Structures
It defines `DVB_B2C2_FLEXCOP`, a tristate common support option depending on `DVB_CORE`, `I2C`, and `RC_CORE`, with multiple frontend/tuner selections. It also defines `DVB_B2C2_FLEXCOP_DEBUG` for optional driver debugging.

## Control Flow
There is no runtime flow. Configuration selection determines whether the shared FlexCop core object and optional debug code are built.

## Dependencies
The option depends on DVB core, I2C, and remote-control core, and selects/depends on frontend demodulator and tuner modules reachable through the DVB subsystem.

## Integration Points
The symbol drives the B2C2 Makefile and is consumed by bus-specific FlexCop drivers that use the common code in this directory.

## Risks
Missing frontend selections can compile out attach paths in `flexcop-fe-tuner.c`. Debug configuration affects logging paths and may change diagnostic availability.

## Test/Build Signals
Configuration should allow the common FlexCop module and debug option. Enabling it should build `b2c2-flexcop.o` and resolve selected frontend attach functions.
