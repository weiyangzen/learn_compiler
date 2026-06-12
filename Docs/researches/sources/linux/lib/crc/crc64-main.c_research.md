# Research: sources/linux/lib/crc/crc64-main.c

## Purpose
Provides exported CRC64 ECMA and CRC64-NVME APIs using generated tables and optional architecture acceleration.

## Important APIs/Data Structures
Defines generic helpers `crc64_be_generic()` and `crc64_nvme_generic()`, exports GPL symbols `crc64_be()` and `crc64_nvme()`, and supports optional arch init via `crc64_mod_init_arch()`.

## Control Flow
The ECMA helper processes MSB-first bytes with `crc64table`. The NVME helper processes reflected bytes with `crc64nvmetable`; the exported `crc64_nvme()` complements the input and output around the selected arch helper. With `CONFIG_CRC64_ARCH`, this file includes `$(SRCARCH)/crc64.h`.

## Dependencies
Depends on `linux/crc64.h`, generated `crc64table.h`, Kconfig arch selection, and architecture headers/objects for arm64, RISC-V, or x86.

## Integration Points
Used by kernel code needing standard CRC64 variants while letting architecture code accelerate the same exported API without changing callers.

## Risks
NVME complement conventions are easy to break if an architecture helper expects external rather than internal CRC state. Generated table content must match ECMA-182 and NVME polynomials. Architecture headers may optimize only a subset of variants.

## Test/Build Signals
Signals include generated table availability, exported CRC64 symbols, optional arch initcall execution, and CRC KUnit tests for `crc64_be()` and `crc64_nvme()`.
