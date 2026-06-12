# Research: sources/linux/drivers/base/regmap/regmap-ac97.c

## Purpose
This file is the AC'97 transport adapter for regmap. It teaches the generic regmap core how to read and write AC'97 codec registers and provides a default volatile-register policy for that bus.

## Important APIs/data structures
The transport-facing structure is `struct snd_ac97`, passed as the regmap bus context. Public APIs are `regmap_ac97_default_volatile()`, `__regmap_init_ac97()`, and `__devm_regmap_init_ac97()`.

The local `ac97_regmap_bus` supplies `reg_read` and `reg_write` hooks implemented by `regmap_ac97_reg_read()` and `regmap_ac97_reg_write()`, which delegate to `ac97->bus->ops`.

## Control flow
The file is thin glue. Drivers provide an AC'97 codec handle and regmap configuration. `__regmap_init_ac97()` or its devm variant calls the generic regmap initializer with the AC'97-specific bus descriptor and the codec object as context.

At runtime, regmap read and write requests call the two local accessors, which forward directly into the AC'97 bus operation table. `regmap_ac97_default_volatile()` identifies status, ID, reset, paging, and other registers that should not be treated as stable cached state.

## Dependencies
This code depends on ALSA AC'97 definitions and operation tables, plus the generic regmap core initialization APIs.

## Integration points
The adapter is selected by `CONFIG_REGMAP_AC97` in `Kconfig` and built by the regmap `Makefile`. AC'97 codec drivers use these init helpers to get standard regmap semantics, including access tables and cache backends from the common regmap core.

## Risks
The adapter itself is simple; the main correctness point is the volatile-register policy. If that list is incomplete, the regcache could incorrectly trust changing status or identification registers. The transport accessors also assume the AC'97 bus methods are synchronous and infallible in the sense that they do not return explicit transport errors.

## Test/build signals
Build signals are the exported init helpers and the `MODULE_DESCRIPTION` and `MODULE_LICENSE` metadata. Useful validation includes basic read/write passthrough, cache behavior on volatile AC'97 registers, and successful device-managed cleanup through the devm initializer.
