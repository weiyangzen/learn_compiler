# Research: sources/linux/drivers/crypto/hisilicon/sec2/Makefile

## Purpose
This Makefile defines the build composition for the newer HiSilicon SEC2 driver family. It names the module target and the two object files that implement its main logic and crypto layer.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_HISI_SEC2) += hisi_sec2.o`: activates the SEC2 driver when the config symbol is enabled.
- `hisi_sec2-objs = sec_main.o sec_crypto.o`: links the main device logic and crypto implementation into a single target.

## Control Flow
- Kbuild evaluates `CONFIG_CRYPTO_DEV_HISI_SEC2`.
- If enabled, it compiles `sec_main.c` and `sec_crypto.c`.
- Those objects are linked into `hisi_sec2.o`, which is the build artifact for the SEC2 driver.

## Dependencies
- Depends on the kernel build system and the `CONFIG_CRYPTO_DEV_HISI_SEC2` symbol.
- Indirectly depends on both translation units remaining compatible, since they are always linked together.

## Integration Points
- Separates the SEC2 implementation from the older `sec/` driver tree at the build-system level.
- Pairs naturally with `sec2/sec.h`, which defines the internal shared data structures used by `sec_main.o` and `sec_crypto.o`.

## Risks
- The Makefile provides no optional subfeature split, so any breakage in either implementation file prevents the whole SEC2 driver from building.
- Because only two objects are listed, structural refactors that add new source files must update this Makefile or they will silently be omitted from the build.

## Test/Build Signals
- The single config symbol is the primary build gate.
- The object list signals a two-part design: one file for device/queue management and one for crypto request handling.
