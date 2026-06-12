# Research: sources/linux/drivers/soc/fsl/qbman/Kconfig

## Purpose
Defines DPAA1 framework and BMan/QMan self-test configuration options.

## Important APIs/Data Structures
`FSL_DPAA` enables the DPAA1 framework and selects `GENERIC_ALLOCATOR`. Additional options enable checking, BMan tests, BMan API tests, QMan tests, QMan API tests, and QMan stash tests.

## Control Flow
Kconfig choices control which DPAA1 core and test objects are built by the QBMan Makefile.

## Dependencies
`FSL_DPAA` requires suitable Freescale/LayerScape or compile-test architecture support and 64-bit DMA addresses. Test API options depend on their parent test modules.

## Integration Points
Gates the DPAA1 BMan and QMan platform drivers, portal drivers, common helpers, and optional self-test modules.

## Risks
Enabling self-tests can exercise hardware at module load and may not be appropriate for production. Disabling checking removes additional API sanity checks for performance.

## Test/Build Signals
DPAA1 builds should include `qbman/` when `FSL_DPAA=y`. Test modules should appear only when the corresponding Kconfig symbols are selected.
