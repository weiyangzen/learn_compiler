# Research: sources/linux/include/linux/reset-controller.h

## Purpose
This header defines the reset controller provider interface. It lets reset controller drivers register a controller device, provide reset/assert/deassert/status callbacks, and translate firmware reset specifiers into controller-local IDs.

## Important APIs/data structures
`struct reset_control_ops` contains provider callbacks `reset`, `assert`, `deassert`, and `status`. `struct reset_controller_dev` stores callbacks, module owner, list state, device and firmware nodes, OF/fwnode translation callbacks, reset count, and a lock. Public registration APIs are `reset_controller_register`, `reset_controller_unregister`, and `devm_reset_controller_register`, with stubs when reset controller support is disabled.

## Control flow
A provider fills `reset_controller_dev`, registers it, and the reset core uses its translation callbacks to resolve consumer specifiers. Consumer operations eventually dispatch to the provider callbacks. Managed registration ties unregister to device lifetime.

## Dependencies
It includes list and mutex headers and forward-declares firmware-node, device-tree, module, and reset controller types.

## Integration points
It integrates reset provider drivers with the consumer APIs in `reset.h`, OF/fwnode bindings, and device-managed resource cleanup.

## Risks
Translation callbacks must validate specifier cell counts and IDs. Provider callbacks may be optional but consumers can fail if required operations are missing. Disabled-config stubs can hide missing reset support if callers do not test their environment.

## Test/build signals
Signals include builds with and without `CONFIG_RESET_CONTROLLER`, provider registration/unregistration tests, fwnode/OF translation tests, consumer assert/deassert/reset calls reaching provider ops, and device-managed cleanup coverage.
