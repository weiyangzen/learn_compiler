# Research: sources/linux/drivers/mtd/nand/raw/atmel/pmecc.h

## Purpose
This header defines the public interface between the Atmel NAND controller driver and the PMECC hardware ECC engine implementation. It hides the PMECC internals while exposing request configuration, lifetime acquisition, ECC session control, correction, and generated-ECC retrieval.

## Important APIs and Data Structures
`struct atmel_pmecc_user_req` is the configuration contract. It carries NAND page size, OOB size, desired or computed ECC strength, total ECC bytes, sector size, sector count, and ECC OOB offset. Constants `ATMEL_PMECC_MAXIMIZE_ECC_STRENGTH`, `ATMEL_PMECC_SECTOR_SIZE_AUTO`, and `ATMEL_PMECC_OOBOFFSET_AUTO` define automatic-selection requests.

The header forward-declares `struct atmel_pmecc` and `struct atmel_pmecc_user`. Exported functions are `devm_atmel_pmecc_get()`, `atmel_pmecc_create_user()`, `atmel_pmecc_reset()`, `atmel_pmecc_enable()`, `atmel_pmecc_disable()`, `atmel_pmecc_wait_rdy()`, `atmel_pmecc_correct_sector()`, `atmel_pmecc_correct_erased_chunks()`, and `atmel_pmecc_get_generated_eccbytes()`.

## Control Flow
A NAND controller first obtains an engine with `devm_atmel_pmecc_get()`. It prepares an `atmel_pmecc_user_req`, passes it to `atmel_pmecc_create_user()`, and then uses the returned user for each page operation. A write enables PMECC, transfers data, waits until ready, copies generated ECC bytes, and disables PMECC. A read enables PMECC, transfers data/OOB, waits until ready, corrects each sector, and disables PMECC.

## Dependencies
The header depends on declarations supplied by the including C files for `struct device`, `bool`, and NAND ECC operation constants. In this source set it is included by `pmecc.c` and `nand-controller.c`.

## Integration Points
This file is the narrow integration point that lets `nand-controller.c` use PMECC without knowing register layouts, BCH scratch buffers, or SoC capability tables. The request structure is also the bridge from NAND core ECC policy and detected flash geometry into PMECC-specific hardware configuration.

## Risks
The API requires callers to treat `atmel_pmecc_enable()` and `atmel_pmecc_disable()` as a balanced pair because the implementation serializes the hardware with a mutex. The `req` object is modified by `atmel_pmecc_create_user()`, so callers must read final `nsectors`, `bytes`, `sectorsize`, and `strength` after the call. Automatic constants use zero or negative sentinel values, so validation must distinguish automatic mode from invalid geometry.

## Test and Build Signals
Build failures here usually indicate missing type declarations, mismatched prototypes with `pmecc.c`, or consumers using PMECC APIs without the proper raw NAND context. Runtime validation is indirect: successful Atmel NAND probe with on-host ECC, expected ECC layout, and corrected/failed ECC stats confirm that this contract is being used correctly.
