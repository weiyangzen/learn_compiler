# Research: sources/linux/drivers/mtd/nand/raw/ingenic/ingenic_ecc.h

## Purpose
This header defines the private Ingenic ECC interface shared by the Ingenic NAND controller and the three hardware ECC/BCH engine drivers. It also provides stubs when the common ECC layer is disabled.

## Important APIs/Data Structures
`struct ingenic_ecc_params` carries the per-step ECC geometry: data size, ECC byte count, and correction strength. `struct ingenic_ecc_ops` defines the engine callback contract: `disable`, `calculate`, and `correct`. `struct ingenic_ecc` stores common engine state: device pointer, ops pointer, I/O base, clock, and mutex.

The public functions are `ingenic_ecc_calculate()`, `ingenic_ecc_correct()`, `ingenic_ecc_release()`, `of_ingenic_ecc_get()`, and `ingenic_ecc_probe()`. If `CONFIG_MTD_NAND_INGENIC_ECC` is not enabled, the calculate/correct/get helpers return `-ENODEV` or `ERR_PTR(-ENODEV)` and release is a no-op.

## Control Flow
Including files use this header to either bind to real ECC functions or stubs based on `IS_ENABLED(CONFIG_MTD_NAND_INGENIC_ECC)`. The NAND controller forms an `ingenic_ecc_params` value from `chip->ecc` fields and calls the calculate/correct wrappers. ECC engine drivers define `ingenic_ecc_ops` instances and rely on `ingenic_ecc_probe()` to allocate and initialize common state.

## Dependencies
The header depends on Linux compiler annotations, error helpers, mutexes, integer types, and errno definitions. It forward-declares clock, device, platform-device, and ECC structures to avoid pulling in large headers.

## Integration Points
This is the type and symbol contract between `ingenic_nand_drv.c`, `ingenic_ecc.c`, `jz4740_ecc.c`, `jz4725b_bch.c`, and `jz4780_bch.c`. The stub section lets the NAND controller source compile even when hardware ECC support is absent.

## Risks
The header is internal to the Ingenic NAND directory, but it exposes low-level register-backed objects to all local users. Callers must honor the locking and clock lifetime implied by `struct ingenic_ecc`; misuse can race the hardware engines. The stubs make disabled ECC failures explicit, but a caller that does not check errors could continue with missing ECC hardware.

## Test/Build Signals
Compile the Ingenic controller with and without `CONFIG_MTD_NAND_INGENIC_ECC` to verify both real declarations and stubs. Module builds of each ECC engine should see the same `struct ingenic_ecc_ops` and `struct ingenic_ecc` layout expected by `ingenic_ecc_probe()`.
