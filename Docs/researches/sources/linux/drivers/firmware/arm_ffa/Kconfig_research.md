# Research: sources/linux/drivers/firmware/arm_ffa/Kconfig

## Purpose

This Kconfig file defines the Arm Firmware Framework for Arm A-profile transport option and the SMCCC-backed FF-A transport selector. It enables the FF-A bus and interface driver on supported Arm64 systems.

## Important APIs/Data Structures

- `ARM_FFA_TRANSPORT` is the main tristate option for the Arm FF-A interface driver.
- `ARM_FFA_SMCCC` is a bool defaulting to `ARM_FFA_TRANSPORT` when Arm64 SMCCC discovery support is available.
- Dependencies require `OF`, `ARM64`, and `HAVE_ARM_SMCCC_DISCOVERY` for the SMCCC transport path.

## Control Flow

- When `ARM_FFA_TRANSPORT` is selected, the build can emit the FF-A bus/core and driver module objects.
- `ARM_FFA_SMCCC` becomes enabled by default for supported builds and activates the SMCCC conduit implementation in the Makefile.
- Help text describes FF-A as a standardized communication interface among secure, normal, and virtualized software images.

## Dependencies

- Depends on device tree and Arm64 platform support for the main transport option.
- Depends on SMCCC discovery support for selecting the SMC/HVC call conduit implementation.
- Integrates with the top-level firmware Kconfig through `source "drivers/firmware/arm_ffa/Kconfig"`.

## Integration Points

- Drives `drivers/firmware/arm_ffa/Makefile`, which builds `ffa-core.o`, `ffa-module.o`, and optionally `smccc.o`.
- Exposes the FF-A stack used by client drivers through the `arm_ffa` bus and public `<linux/arm_ffa.h>` API.
- Ties platform firmware discovery to the Arm secure monitor or hypervisor conduit chosen by SMCCC.

## Risks

- Enabling the driver without a usable SMCCC conduit causes runtime initialization to fail even though compilation succeeds.
- The main option is restricted to Arm64 and OF; platforms using a different firmware enumeration path would need dependency changes.
- A default-on helper symbol must stay aligned with Makefile rules so transport functions are not missing at link time.

## Test/Build Signals

- Build signal: `CONFIG_ARM_FFA_TRANSPORT` builds the FF-A bus and driver objects.
- Build signal: `CONFIG_ARM_FFA_SMCCC` adds `smccc.o` to the FF-A transport object list.
- Runtime signal: FF-A initialization should find a compatible SMCCC conduit and firmware version on supported platforms.
