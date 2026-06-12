# Research: sources/linux/drivers/mtd/nand/raw/atmel/pmecc.c

## Purpose
This file implements the Atmel Programmable Multibit ECC Controller engine. PMECC is a hardware-assisted BCH implementation: the controller generates remainders/ECC bytes and an error-location block finds roots, while this driver computes the software BCH steps needed to transform syndromes into a correction polynomial.

## Important APIs and Data Structures
The exported API is `devm_atmel_pmecc_get()`, `atmel_pmecc_create_user()`, `atmel_pmecc_reset()`, `atmel_pmecc_enable()`, `atmel_pmecc_disable()`, `atmel_pmecc_wait_rdy()`, `atmel_pmecc_correct_sector()`, `atmel_pmecc_correct_erased_chunks()`, and `atmel_pmecc_get_generated_eccbytes()`.

`struct atmel_pmecc` stores device, capabilities, PMECC and PMERRLOC register bases, and a mutex that serializes hardware sessions. `struct atmel_pmecc_user_req` describes page/OOB/ECC requirements. `struct atmel_pmecc_user` caches hardware config registers and owns scratch arrays for BCH syndrome substitution, Berlekamp-style sigma polynomial computation, and error-location handling. `struct atmel_pmecc_caps` captures supported strengths, error-location register offset, erased-chunk behavior, and clock-control needs.

## Control Flow
Probe matches SoC caps, maps PMECC and error-location resources, optionally sets PMECC clock timing, disables interrupts, resets hardware, and stores drvdata. Consumer drivers call `devm_atmel_pmecc_get()`, which either follows the `ecc-engine` phandle to an existing platform PMECC device or creates a legacy in-place PMECC object from NAND resources.

User creation validates and normalizes the request in `atmel_pmecc_prepare_user_req()`, choosing sector size, ECC strength, total ECC bytes, sector count, and OOB offset. It then allocates one packed scratch area, retrieves shared Galois-field tables for 512-byte or 1024-byte sectors, computes register-cache values, and returns a per-NAND PMECC user.

During writes, the NAND controller enables PMECC in write mode, streams page data, waits for readiness, and calls `atmel_pmecc_get_generated_eccbytes()`. During reads, it enables read/auto mode, streams data and OOB, waits for readiness, then calls `atmel_pmecc_correct_sector()` per ECC sector. Correction reads hardware syndrome remainders, computes syndromes, derives the sigma polynomial, asks PMERRLOC to locate error bits, and flips bits in data or ECC bytes.

## Dependencies
The file depends on raw NAND constants for ECC operation values, Linux platform/OF helpers, MMIO accessors, polling helpers, device-managed allocation, and `pmecc.h`. It is consumed by `atmel/nand-controller.c` through exported GPL symbols.

## Integration Points
PMECC is a separate platform driver named `atmel-pmecc` with OF compatibles for `atmel,at91sam9g45-pmecc`, `atmel,sama5d4-pmecc`, and `atmel,sama5d2-pmecc`. Legacy NAND nodes with `atmel,has-pmecc` can still instantiate PMECC from resource indexes 1 and 2. The driver feeds MTD ECC stats indirectly through the NAND controller callbacks.

## Risks
The BCH math is hand implemented and sensitive to scratch-array sizing, GF table dimensions, and primitive polynomial validity. `atmel_pmecc_enable()` locks the hardware mutex and must be followed by `atmel_pmecc_disable()` on every non-raw path. Request preparation silently maximizes ECC within available OOB, so DT/OOB mistakes can change selected strength. PMERRLOC root-count mismatch returns `-EBADMSG`, and erased-page handling depends on SoC caps plus NAND-layer fallback.

## Test and Build Signals
Build requires the Atmel raw NAND driver path and platform OF support. Runtime signals include successful `ecc-engine` phandle resolution or legacy `atmel,has-pmecc` handling, selected ECC step/strength from the NAND controller, PMECC readiness timeouts, PMERRLOC calculation timeouts, ECC corrected/failed statistics, and clean probe of the `atmel-pmecc` platform device.
