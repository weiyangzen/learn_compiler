# Research: sources/linux/drivers/firmware/arm_ffa/Makefile

## Purpose

This Makefile builds the Arm FF-A bus core, interface driver, and optional SMCCC transport glue according to FF-A Kconfig symbols.

## Important APIs/Data Structures

- `ffa-bus-y = bus.o` forms the bus/core portion.
- `ffa-driver-y = driver.o` forms the FF-A interface driver portion.
- `ffa-transport-$(CONFIG_ARM_FFA_SMCCC) += smccc.o` adds the SMCCC conduit implementation when enabled.
- `ffa-core-objs` and `ffa-module-objs` aggregate the objects emitted as `ffa-core.o` and `ffa-module.o`.

## Control Flow

- Kbuild always defines the object groups, then expands transport objects according to `CONFIG_ARM_FFA_SMCCC`.
- `obj-$(CONFIG_ARM_FFA_TRANSPORT)` emits `ffa-core.o` and `ffa-module.o` when the main FF-A transport option is enabled.
- The split lets the bus register as core infrastructure while the interface driver and transport are grouped separately.

## Dependencies

- Depends on `ARM_FFA_TRANSPORT` and `ARM_FFA_SMCCC` from the local Kconfig.
- Depends on source files `bus.c`, `driver.c`, and optionally `smccc.c`.
- Depends on Kbuild multi-object module semantics using `*-objs`.

## Integration Points

- Integrates with the top-level firmware Makefile through unconditional traversal of `arm_ffa/`.
- Produces the bus component that exports `ffa_bus_type` and the module component that initializes firmware communication.
- Aligns with `common.h`, where `ffa_transport_init()` is provided by `smccc.c` only when SMCCC support is configured.

## Risks

- If `CONFIG_ARM_FFA_SMCCC` is off, `ffa_transport_init()` resolves to the inline `-EOPNOTSUPP` stub, so runtime initialization cannot proceed.
- Object grouping changes can affect initcall ordering between bus registration and driver initialization.
- Missing an object in `ffa-module-objs` would likely surface as unresolved symbols in FF-A operations.

## Test/Build Signals

- Build signal: enabling `ARM_FFA_TRANSPORT` generates both `ffa-core` and `ffa-module` outputs.
- Build signal: enabling `ARM_FFA_SMCCC` includes `smccc.o` and resolves the non-stub transport init.
- Runtime signal: module aliases `ffa-core` and `arm-ffa` should correspond to built components.
