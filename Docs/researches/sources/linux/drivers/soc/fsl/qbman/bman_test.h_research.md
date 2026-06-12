# Research: sources/linux/drivers/soc/fsl/qbman/bman_test.h

## Purpose
Declares shared BMan self-test interfaces.

## Important APIs/Data Structures
Includes private BMan declarations and declares `void bman_test_api(void)`. It also sets `pr_fmt` for test logging.

## Control Flow
No runtime flow.

## Dependencies
Depends on `bman_priv.h`, so tests can access internal revision and helper declarations.

## Integration Points
Included by `bman_test.c` and `bman_test_api.c` to share the API-test function declaration and BMan internals.

## Risks
Tests depend on private internals, so refactors in BMan core can require self-test updates.

## Test/Build Signals
Successful `bman-test` compilation with API tests enabled validates this declaration.
