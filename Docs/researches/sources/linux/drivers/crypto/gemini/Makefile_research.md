# Research: sources/linux/drivers/crypto/gemini/Makefile

## Purpose
This makefile fragment declares the build composition for the Gemini/SL3516 crypto driver. It tells Kbuild which objects are produced when `CONFIG_CRYPTO_DEV_SL3516` is enabled and groups the core, cipher, and RNG source files into the final module.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_SL3516) += sl3516-ce.o`: top-level conditional object selection.
- `sl3516-ce-y += sl3516-ce-core.o sl3516-ce-cipher.o sl3516-ce-rng.o`: component object list contributing to `sl3516-ce.o`.

## Control Flow
- There is no runtime control flow in the makefile itself.
- At build time, Kbuild includes `sl3516-ce-core.o`, `sl3516-ce-cipher.o`, and `sl3516-ce-rng.o` in the `sl3516-ce` module whenever the SL3516 crypto config symbol is enabled.
- This build composition mirrors the runtime split: probe/lifecycle in `sl3516-ce-core.c`, skcipher logic in `sl3516-ce-cipher.c`, and hw_random support in `sl3516-ce-rng.c`.

## Dependencies
- Depends on the kernel Kbuild system and the `CONFIG_CRYPTO_DEV_SL3516` Kconfig symbol.
- Couples directly to the presence and names of the three source files listed in this work item.

## Integration Points
- This file is the build-time integration point that turns the three Gemini source files into one driver module.
- Any new feature file for this driver would need to be added here to be linked into the module.

## Risks
- The object list is minimal, so filename drift or renaming any of the component sources would break the build immediately.
- Because all functionality is linked into one module, unresolved symbol or include problems in any listed source block the whole SL3516 driver.

## Test/Build Signals
- Primary signal is build success when `CONFIG_CRYPTO_DEV_SL3516` is enabled.
- A missing object, wrong filename, or unresolved symbol in the listed sources surfaces directly as a Kbuild or linker failure.
- There are no runtime tests here; runtime coverage depends on the module probing successfully once built.
