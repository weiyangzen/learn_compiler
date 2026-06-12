# Research: sources/linux/drivers/crypto/marvell/cesa/Makefile

## Purpose
This Makefile defines the object composition of the Marvell CESA driver.

## Important APIs / Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_MARVELL_CESA) += marvell-cesa.o`
- `marvell-cesa-objs := cesa.o cipher.o hash.o tdma.o`

## Control Flow
When CESA is enabled, kbuild links the core driver, cipher implementation, hash implementation, and TDMA support into `marvell-cesa.o`.

## Dependencies
- Linux kbuild and the CESA config symbol.

## Integration Points
- Combines the files in this work item (`cesa.c`, `cesa.h`, `cipher.c`) with companion hash and TDMA files outside the requested subset.

## Risks
- The object list is the glue between queue/engine management and algorithm implementations; omissions break registration or runtime execution.

## Test / Build Signals
- Link success of `marvell-cesa.o` is the primary signal.
- Missing-symbol failures often reflect drift between this object list and declarations in `cesa.h`.
