# Research: sources/linux/drivers/firmware/arm_ffa/common.h

## Purpose

This header shares internal Arm FF-A declarations between the bus, driver, and transport implementation. It defines the FF-A call function type and declares device matching and transport initialization helpers.

## Important APIs/Data Structures

- `typedef struct arm_smccc_1_2_regs ffa_value_t` gives FF-A calls a register-bundle representation.
- `typedef void (ffa_fn)(ffa_value_t, ffa_value_t *)` describes the transport invocation function signature.
- `ffa_device_is_valid()` and `ffa_device_match_uuid()` are internal bus/driver helpers.
- `ffa_transport_init()` initializes the configured transport and returns an invocation function pointer.
- When `CONFIG_ARM_FFA_SMCCC` is disabled, `ffa_transport_init()` is an inline stub returning `-EOPNOTSUPP`.

## Control Flow

- Including files get common FF-A and SMCCC headers, plus error helper definitions.
- The `CONFIG_ARM_FFA_SMCCC` conditional selects either an external transport initializer from `smccc.c` or a compile-time fallback stub.
- The interface driver calls `ffa_transport_init()` early in `ffa_init()` to populate its global FF-A invocation hook.

## Dependencies

- Depends on `<linux/arm_ffa.h>` for public FF-A device and driver types.
- Depends on `<linux/arm-smccc.h>` for SMCCC register definitions and conduit call types.
- Depends on Linux error values for the inline unsupported case.

## Integration Points

- Connects `driver.c` to `smccc.c` without exposing transport internals publicly.
- Connects the bus to the interface driver for FF-A v1.0 UUID completion and device validity checks.
- Provides the shared function-pointer ABI used for every FF-A firmware call in the driver.

## Risks

- The function pointer type must match the SMCCC 1.2 call ABI exactly; mismatch would corrupt register arguments or results.
- The stub behavior means builds without SMCCC transport compile but fail FF-A runtime initialization.
- Internal declarations must stay synchronized with exported definitions in `bus.c` and `driver.c`.

## Test/Build Signals

- Build signal: all FF-A source files include this header without duplicate declarations.
- Build signal: disabling `CONFIG_ARM_FFA_SMCCC` should still compile through the inline stub.
- Runtime signal: with SMCCC enabled, `ffa_transport_init()` should set a non-NULL invocation function before any FF-A command is issued.
