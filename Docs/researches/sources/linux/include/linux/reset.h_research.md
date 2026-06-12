# Research: sources/linux/include/linux/reset.h

## Purpose
This header defines the reset consumer API. It provides operations for asserting, deasserting, resetting, acquiring, releasing, bulk handling, optional resets, shared vs exclusive ownership, device-managed variants, OF/fwnode lookup, and reset arrays.

## Important APIs/data structures
`struct reset_control_bulk_data` stores a reset ID and resolved `reset_control`. `enum reset_control_flags` encodes exclusive/shared, optional, acquired/released, and deasserted initial states. Core APIs include `reset_control_reset`, `reset_control_assert`, `reset_control_deassert`, `reset_control_status`, `reset_control_acquire`, bulk variants, low-level getters, device reset helpers, devm getters, OF getters, and array getters.

## Control flow
Consumers get reset controls with flags matching ownership needs. Exclusive controls are used directly or acquired/released around temporary ownership. Shared controls use reference-counted deassert/assert semantics and cannot be reset like exclusive controls. Optional getters return `NULL` or success when a reset is absent. Managed getters arrange cleanup on driver detach.

## Dependencies
It includes bits, err, errno, OF, and types. It forward-declares device, device-node, fwnode, and reset-control structures.

## Integration points
It integrates device drivers with reset providers registered through `reset-controller.h`, device-tree/fwnode reset specifiers, devres cleanup, and bulk resource handling.

## Risks
Mixing shared and exclusive semantics can deadlock or incorrectly reassert shared hardware. Optional APIs must be checked for `NULL`, while non-optional disabled stubs return errors. Deasserted managed variants affect hardware state during probe and remove.

## Test/build signals
Signals include builds with and without `CONFIG_RESET_CONTROLLER`, driver probe paths using optional/non-optional resets, bulk get/assert/deassert tests, devm cleanup tests, shared reference counting, and reset array handling.
