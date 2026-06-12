# Research: sources/linux/drivers/hsi/clients/Makefile

## Purpose
This Makefile maps HSI client Kconfig symbols to client driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_NOKIA_MODEM) += nokia-modem.o`
- `obj-$(CONFIG_SSI_PROTOCOL) += ssi_protocol.o`
- `obj-$(CONFIG_CMT_SPEECH) += cmt_speech.o`
- `obj-$(CONFIG_HSI_CHAR) += hsi_char.o`

## Control Flow
There is no runtime flow. Kbuild includes each object when its corresponding configuration symbol is enabled.

## Dependencies
- Consumes client symbols from `drivers/hsi/clients/Kconfig`.
- Relies on the parent HSI Makefile recursing into the clients directory.

## Integration Points
- Builds the drivers registered by `cmt_speech.c`, `hsi_char.c`, and `nokia-modem.c`.
- The `ssi_protocol.o` target is required by CMT speech and Nokia modem configurations, although the source is outside this work item.

## Risks
- Object names must match module aliases and driver registration names closely enough for expected module loading and diagnostics.
- Build ordering is configuration-driven; missing dependency declarations in Kconfig would surface as link or probe-time failures here.

## Test/Build Signals
- Enabling each client symbol should add exactly the corresponding object to the build.
- Allmodconfig or targeted HSI module builds should verify that these object targets compile with their declared dependencies.
