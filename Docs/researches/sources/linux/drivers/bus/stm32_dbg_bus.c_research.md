# Research: sources/linux/drivers/bus/stm32_dbg_bus.c

## Purpose

This file implements an OP-TEE backed STM32 debug-access bus. It bridges a platform “debug bus” node into the STM32 firewall framework and delegates the actual decision to grant debug access to a secure-world pseudo trusted application (PTA).

## Important APIs/Data Structures

- `struct stm32_dbg_bus` stores the device pointer and an opened TEE context.
- `stm32_dbg_bus_grant_access()` is the security-critical firewall callback. It validates a debug profile and invokes the PTA command `PTA_CMD_GRANT_DBG_ACCESS`.
- `stm32_dbg_bus_plat_probe()` creates and registers a `struct stm32_firewall_controller` with type `STM32_PERIPHERAL_FIREWALL`, then populates child devices on the debug bus.
- `stm32_dbg_bus_probe()` is the OP-TEE client-driver probe that opens the TEE context and initializes the singleton global `stm32_dbg_bus_priv`.
- `stm32_dbg_pta_open_session()` and `stm32_dbg_pta_close_session()` encapsulate TEE session handling per firewall request.

## Control Flow

- Module init registers both a TEE client driver and a platform driver.
- When the OP-TEE device with the expected UUID appears, `stm32_dbg_bus_probe()` allocates the singleton private structure, opens a TEE context restricted to OP-TEE implementations, and stores it globally.
- Separately, the platform driver probe defers with `-EPROBE_DEFER` until that OP-TEE context exists.
- Once available, `stm32_dbg_bus_plat_probe()` allocates a firewall controller, fills in grant/release callbacks, registers it with the STM32 firewall core, calls `stm32_firewall_populate_bus()` to screen child nodes, enables runtime PM, and populates platform children.
- A consumer asking for firewall access eventually drives `stm32_dbg_bus_grant_access()`, which opens a TEE session, invokes the PTA with the requested debug profile, interprets PTA failure as access denial, and closes the session.
- TEE-device remove closes the TEE context, clears the singleton, and depopulates the OP-TEE-side device tree subtree.

## Dependencies

- STM32 firewall framework headers and registration APIs.
- TEE client driver infrastructure and OP-TEE-specific matching.
- OF child population and runtime PM.

## Integration Points

- The secure-world PTA is the authoritative policy engine; this file is only a transport and registration layer.
- The STM32 firewall core treats this driver as a `stm32_firewall_controller`, so any child node using `access-controllers` can be screened through it.
- Platform-child probing depends on both firewall registration and prior OP-TEE context availability.

## Risks

- The implementation assumes only one instance exists and stores it in the global `stm32_dbg_bus_priv`; a second instance is rejected with `-EBUSY`.
- Access decisions happen per PTA call, so OP-TEE availability or session failures directly block debug-bus consumers.
- The platform remove path is not implemented; unregister logic is tied to the TEE client remove side, which means teardown ordering across the two drivers must stay aligned.
- `release_access` is intentionally a no-op, so any secure-world revocation semantics must be handled elsewhere.

## Test/Build Signals

- Build signal: both `module_init()`/`module_exit()` paths must compile and link against the TEE and firewall frameworks.
- Probe signal: the platform driver should defer until the OP-TEE client probe has opened the TEE context.
- Access signal: successful firewall grants require the PTA session open and invoke steps to return success.
- Failure signal: denied or malformed debug-profile requests become `-EACCES` or `-EOPNOTSUPP` from the grant callback.
