# Research: sources/linux/drivers/crypto/bcm/Makefile

## Purpose
This Makefile assembles the Broadcom SPU crypto driver as a composite Kbuild object. It controls whether the driver is built and identifies the translation units that are linked into `bcm_crypto_spu.o`.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_BCM_SPU) := bcm_crypto_spu.o`: enables the driver when the Broadcom SPU config symbol is set.
- `bcm_crypto_spu-objs := util.o spu.o spu2.o cipher.o`: defines the object list that forms the composite module/object.
- Commented `CFLAGS_*.o := -DDEBUG` lines document the intended per-file debug instrumentation switch points.

## Control Flow
- Kbuild evaluates the config-gated `obj-*` assignment.
- When enabled, it links `util.o`, `spu.o`, `spu2.o`, and `cipher.o` into one output object named `bcm_crypto_spu.o`.
- Developers can locally uncomment per-object `CFLAGS_*` lines to compile selected source files with extra debug tracing.

## Dependencies
- A `CONFIG_CRYPTO_DEV_BCM_SPU` Kconfig symbol.
- The four listed object files must exist and compile successfully together.
- Kbuild support for composite objects and per-object CFLAGS overrides.

## Integration Points
- Defines that `cipher.c` is only one slice of the Broadcom driver; it depends on helper logic in `util.o`, hardware-specific protocol builders in `spu.o`/`spu2.o`, and is not meant to stand alone.
- Offers a low-friction debug path for targeted instrumentation without changing source code.

## Risks
- Manual uncommenting of debug CFLAGS is easy to forget or accidentally commit in local workflows.
- The object list is hand-maintained; if source files are added or renamed, stale build composition is possible.

## Test/Build Signals
- The primary build signal is successful linkage of `bcm_crypto_spu.o` from four objects under `CONFIG_CRYPTO_DEV_BCM_SPU`.
- The commented debug CFLAGS are the only explicit test/debug affordances visible in this file.
