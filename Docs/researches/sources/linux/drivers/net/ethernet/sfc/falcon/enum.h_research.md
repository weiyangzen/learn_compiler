# Research: sources/linux/drivers/net/ethernet/sfc/falcon/enum.h

## Purpose

This header defines core Falcon enum values and loopback/reset helper masks. It provides stable identifiers for loopback modes used by self-tests and PHY/MAC configuration, plus reset types used by reset scheduling and recovery logic.

## Important APIs/data structures

- `enum ef4_loopback_mode` enumerates no-loopback, datapath, MAC/controller, PHY, cross-port, and wireside loopback modes.
- `LOOPBACK_TEST_MAX` limits the self-test loopback range to `LOOPBACK_PMAPMD`.
- `LOOPBACKS_INTERNAL`, `LOOPBACKS_WS`, `LOOPBACKS_EXTERNAL()`, `LOOPBACK_MASK()`, `LOOPBACK_INTERNAL()`, `LOOPBACK_EXTERNAL()`, `LOOPBACK_CHANGED()`, and `LOOPBACK_OUT_OF()` classify and compare loopback states.
- `enum reset_type` defines reset scopes and reset reasons, including invisible, all, world, datapath, disable, watchdog, interrupt error, RX recovery, DMA error, and TX skip cases.

## Control flow

The file has no executable runtime flow. Its macros are used by callers to branch on loopback class and reset scope. Reset methods are ordered by increasing scope before `RESET_TYPE_MAX_METHOD`; later values are reasons that driver code maps to a method.

## Dependencies

This header is self-contained except for normal C preprocessing. Its enum and macro values are consumed by Falcon driver files including `efx.c`, `ethtool.c`, self-test code, PHY code, and reset handling.

## Integration points

Loopback names in `efx.c` must stay aligned with `enum ef4_loopback_mode`, as noted by the file comment. Reset names and reset mapping logic in `efx.c` and NIC type callbacks must stay aligned with `enum reset_type`. Ettool self-test reporting uses these loopback constants to generate test labels and select supported loopback modes.

## Risks

- Adding, removing, or reordering loopback enum values without updating name tables and masks will corrupt diagnostics or self-test labeling.
- Loopback masks use `1 << mode`; values must remain within the width of the integer mask used by callers.
- Reset method ordering is semantically significant because reset pending bits are cleared according to method scope.
- The comment typo around reset reasons is harmless but signals that documentation may lag implementation if enums change.

## Test/build signals

Build validation catches missing enum references, but semantic validation requires self-test output matching loopback names, correct internal/external loopback behavior, and reset scheduling logs using the expected reset type names. Reset tests should cover both direct method values and reason values mapped by NIC type callbacks.
