# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-boot-vector.c

## Purpose
Initializes the per-core Octeon boot-vector table and publishes it through the executive API.

## Important APIs/Data Structures
- Key functions: `cvmx_boot_vector_init()`
- Data structures/types: `struct cvmx_boot_vector_element`
- Notable macros/constants: `VECTOR_TABLE_SIZE`
- Exported symbols: `cvmx_boot_vector_get`

## Control Flow
`cvmx_boot_vector_get()` allocates a named bootmem block once and uses `cvmx_boot_vector_init()` to clear the table, compute its physical address, and program the boot-location CSRs that steer reset vectors.

## Dependencies
- Headers: `<asm/octeon/cvmx-boot-vector.h>`
- Representative call dependencies: `cvmx_boot_vector_init()` -> `memset()`, `cvmx_ptr_to_phys()`, `OCTEON_IS_OCTEON1PLUS()`, `cvmx_write_csr()`, `CVMX_MIO_BOOT_LOC_CFGX()`

## Integration Points
Exports `cvmx_boot_vector_get()` for Octeon executive/platform users that need software-managed reset-vector redirection.

## Risks
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
