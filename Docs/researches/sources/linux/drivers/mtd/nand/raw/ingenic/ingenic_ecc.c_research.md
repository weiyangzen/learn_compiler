# Research: sources/linux/drivers/mtd/nand/raw/ingenic/ingenic_ecc.c

## Purpose
This file provides the shared Ingenic ECC controller framework used by the JZ4740, JZ4725B, and JZ4780 ECC/BCH engines. It wraps per-engine operations, obtains ECC controller devices from device tree phandles, manages controller clock lifetime, and provides a common probe helper.

## Important APIs/Data Structures
The exported APIs are `ingenic_ecc_calculate()`, `ingenic_ecc_correct()`, `of_ingenic_ecc_get()`, `ingenic_ecc_release()`, and `ingenic_ecc_probe()`. The central data structure is `struct ingenic_ecc`, defined in the paired header, containing the device pointer, operation table, register base, clock, and mutex. The operation contract is `struct ingenic_ecc_ops`, whose `calculate`, `correct`, and `disable` callbacks are supplied by each hardware engine through OF match data.

## Control Flow
`ingenic_ecc_calculate()` and `ingenic_ecc_correct()` simply dispatch into the active engine's ops. `of_ingenic_ecc_get()` parses an `ecc-engine` phandle from the NAND node, falling back to the deprecated `ingenic,bch-controller` property, and then calls the internal `ingenic_ecc_get()`. `ingenic_ecc_get()` finds the platform device for that node, defers probing if the device or driver data is missing, enables the ECC clock, and returns the controller state. `ingenic_ecc_release()` disables the clock and releases the device reference. `ingenic_ecc_probe()` allocates common state, obtains ops from match data, maps resource 0, disables the hardware, gets the clock, initializes the mutex, and stores driver data.

## Dependencies
This layer depends on OF platform-device lookup, platform driver data, clock management, memory-mapped I/O resources, and the per-engine files in this work item that pass `ingenic_ecc_ops` through OF match data. It includes only the local `ingenic_ecc.h` contract for cross-file coupling.

## Integration Points
The main NAND controller calls `of_ingenic_ecc_get()` during probe and later calls `ingenic_ecc_calculate()` and `ingenic_ecc_correct()` from its NAND ECC callbacks. The engine drivers use `ingenic_ecc_probe()` as their platform probe or as a first step before additional clock setup.

## Risks
The wrapper functions do not validate `ecc`, `ops`, or individual callbacks at call time; correctness depends on successful probe and match data. `ingenic_ecc_get()` enables the clock but does not check the return value from `clk_prepare_enable()`. Users must call `ingenic_ecc_release()` exactly once for every successful get to avoid clock/reference leaks.

## Test/Build Signals
Build signals are exported symbol resolution between `ingenic_nand_drv.c` and the ECC engines. Runtime signals include probe deferral until the ECC engine platform device has driver data, successful clock acquisition, and NAND attach succeeding when `ecc-engine` points at a probed ECC controller.
