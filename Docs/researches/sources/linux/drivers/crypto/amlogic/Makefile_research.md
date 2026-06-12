# Research: sources/linux/drivers/crypto/amlogic/Makefile

## Purpose
Specifies the Amlogic GXL crypto driver's object composition. It always links the core and cipher files into a single `amlogic-gxl-crypto` object when the main Kconfig symbol is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_AMLOGIC_GXL) += amlogic-gxl-crypto.o`
- `amlogic-gxl-crypto-y := amlogic-gxl-core.o amlogic-gxl-cipher.o`

## Control Flow
No runtime flow exists here; the Makefile simply ensures there are only two translation units in the driver. That means all feature gating happens through Kconfig conditionals inside those source files rather than through optional object selection.

## Dependencies
Depends on the `CRYPTO_DEV_AMLOGIC_GXL` Kconfig symbol and the Kbuild system.

## Integration Points
- Couples directly to `amlogic-gxl-core.c` and `amlogic-gxl-cipher.c`.
- Because there are no optional feature objects, debug support must remain fully encapsulated by preprocessor guards inside those files.

## Risks
The main risk is assuming optional features can be split into separate objects later without updating this file. Since core and cipher are always linked together, cross-file prototypes in `amlogic-gxl.h` are mandatory and any drift there becomes a link failure.

## Test/Build Signals
Successful build of `amlogic-gxl-crypto.o` is the primary signal. Runtime registration of the two AES skcipher algorithms confirms the linked object contains both source files and initialized correctly.
