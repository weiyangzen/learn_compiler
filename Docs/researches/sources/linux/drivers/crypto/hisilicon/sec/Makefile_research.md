# Research: sources/linux/drivers/crypto/hisilicon/sec/Makefile

## Purpose
This Makefile defines how the legacy HiSilicon SEC driver is built inside the kernel tree. It declares the module composition for the SEC v1 platform driver and its crypto-algorithm layer.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_HISI_SEC) += hisi_sec.o`: enables the aggregated object when the kernel config selects the driver.
- `hisi_sec-y = sec_algs.o sec_drv.o`: lists the two constituent translation units linked into `hisi_sec.o`.

## Control Flow
- Kbuild checks `CONFIG_CRYPTO_DEV_HISI_SEC`.
- When enabled, it builds `sec_algs.c` and `sec_drv.c`.
- Those objects are linked into the composite `hisi_sec.o` module/object, which combines crypto registration logic from `sec_algs.c` with the platform/queue driver from `sec_drv.c`.

## Dependencies
- Depends on the kernel Kbuild system and the config symbol `CONFIG_CRYPTO_DEV_HISI_SEC`.
- Indirectly depends on `sec_algs.c` and `sec_drv.c` compiling cleanly together, since both are always part of the same target.

## Integration Points
- Links the algorithm provider and hardware driver into one unit, so `sec_algs.c` can call queue-management functions defined in `sec_drv.c` without needing a separate module boundary.
- Serves as the build entry for the legacy SEC implementation distinct from the newer `sec2` driver family.

## Risks
- There is no optional split between queue driver and algorithm provider; any compile or link issue in either file breaks the whole SEC target.
- The Makefile is intentionally minimal, so feature selection granularity is entirely pushed into C preprocessor/config logic elsewhere.

## Test/Build Signals
- The sole build signal is `CONFIG_CRYPTO_DEV_HISI_SEC`; successful builds require both `sec_algs.o` and `sec_drv.o`.
- The object naming (`hisi_sec.o`) indicates this source set is intended to produce one kernel driver artifact rather than separate helper libraries.
