# Research: sources/linux/drivers/firmware/arm_ffa/smccc.c

## Purpose

This file provides the SMCCC transport implementation for Arm FF-A calls. It selects either SMC or HVC as the conduit and returns an invocation function compatible with the FF-A driver.

## Important APIs/Data Structures

- `__arm_ffa_fn_smc()` wraps `arm_smccc_1_2_smc()`.
- `__arm_ffa_fn_hvc()` wraps `arm_smccc_1_2_hvc()`.
- `ffa_transport_init()` validates SMCCC version and conduit, then stores the chosen wrapper in the caller-provided `ffa_fn **`.
- `enum arm_smccc_conduit` identifies `SMCCC_CONDUIT_SMC`, HVC, or no conduit.

## Control Flow

- `ffa_transport_init()` first requires SMCCC version 1.2 or newer.
- It asks firmware for the SMCCC 1.1 conduit.
- If no conduit is available, it logs an error and returns `-EOPNOTSUPP`.
- If the conduit is SMC, it selects the SMC wrapper; otherwise it selects the HVC wrapper.
- Later FF-A driver calls invoke the selected wrapper for every FF-A firmware command.

## Dependencies

- Depends on `<linux/arm-smccc.h>` through `common.h` for register structures and SMCCC call functions.
- Depends on kernel printk for error reporting.
- Depends on `CONFIG_ARM_FFA_SMCCC` selecting this file in the FF-A Makefile.

## Integration Points

- Integrates the generic FF-A driver with platform-specific secure monitor or hypervisor call mechanics.
- Supplies the concrete implementation behind `ffa_transport_init()` declared in `common.h`.
- The selected `ffa_fn` is stored globally in `driver.c` as `invoke_ffa_fn`.

## Risks

- A platform with no discovered conduit cannot run the FF-A driver even if the code builds.
- Selecting HVC for all non-SMC conduits assumes the only other valid conduit is HVC after excluding NONE.
- SMCCC 1.2 register ABI compatibility is mandatory; older SMCCC firmware is rejected.

## Test/Build Signals

- Build signal: with `CONFIG_ARM_FFA_SMCCC`, this file must compile and provide `ffa_transport_init()`.
- Runtime signal: `ffa_transport_init()` returns 0 and sets a function pointer on systems exposing SMC or HVC.
- Failure signal: invalid conduit logs an error and propagates `-EOPNOTSUPP` to FF-A initialization.
