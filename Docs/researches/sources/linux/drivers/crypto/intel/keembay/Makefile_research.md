# Research: sources/linux/drivers/crypto/intel/keembay/Makefile

## Purpose
This Makefile describes how the Keem Bay OCS crypto subsystem is assembled. It builds separate modules for AES/SM4, ECC, and HCU, and composes the AES and HCU modules from a framework-facing core plus a low-level hardware helper.

## Important APIs/Data Structures
- `keembay-ocs-aes-objs := keembay-ocs-aes-core.o ocs-aes.o` splits symmetric cipher support between Crypto API glue and MMIO/DMA primitives.
- `keembay-ocs-hcu-objs := keembay-ocs-hcu-core.o ocs-hcu.o` does the same for hashing.
- `keembay-ocs-ecc.o` is built from a single source file.

## Control Flow
- Kbuild includes each object list only when the matching `CONFIG_CRYPTO_DEV_KEEMBAY_OCS_*` symbol is enabled.
- Composite object linkage makes `ocs-aes.h` and `ocs-hcu.h` internal interfaces between the core and helper halves of each driver.

## Dependencies
- Controlled entirely by the Kconfig symbols declared in the sibling `Kconfig`.
- Implicitly depends on Crypto Engine and platform-driver infrastructure because the linked sources do.

## Integration Points
- The object split shows architectural intent: `keembay-ocs-*-core.c` owns Crypto API registration and request plumbing, while `ocs-*.c` owns hardware register programming and DMA-linked-list operations.

## Risks
- Internal helper APIs are not isolated behind separate modules, so refactors across core/helper boundaries require coordinated changes to both the Makefile and headers.
- Algorithm availability can vary substantially with config booleans even though the top-level module names stay constant.

## Test/Build Signals
- Successful builds should produce `keembay-ocs-aes`, `keembay-ocs-ecc`, and `keembay-ocs-hcu` objects/modules when their config symbols are enabled.
- Link failures here usually indicate mismatches between core files and the helper headers they consume.
