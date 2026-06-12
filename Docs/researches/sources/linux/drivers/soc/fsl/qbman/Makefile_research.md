# Research: sources/linux/drivers/soc/fsl/qbman/Makefile

## Purpose
Builds DPAA1 BMan/QMan core support and optional self-test modules.

## Important APIs/Data Structures
`CONFIG_FSL_DPAA` builds BMan/QMan CCSR, portal, core API, and `dpaa_sys.o`. `bman-test-y` and `qman-test-y` assemble optional test modules with API/stash components selected by Kconfig.

## Control Flow
Kbuild links the object groups based on DPAA and test configuration symbols.

## Dependencies
Depends on `qbman/Kconfig` for selection and on source files outside this work item for QMan objects named here.

## Integration Points
This is the build bridge for DPAA1 buffer/queue manager support and test modules.

## Risks
Because this Makefile names both BMan and QMan objects, partial source availability in a subset must not be mistaken for full subsystem coverage. Object naming errors can break module composition.

## Test/Build Signals
`CONFIG_FSL_DPAA` should compile the core object list. Enabling `FSL_BMAN_TEST_API` should include `bman_test_api.o` in `bman-test`.
