# Research: sources/linux/drivers/char/ipmi/kcs_bmc.c

## Purpose
Provides the common broker layer for BMC-side KCS devices. It tracks registered KCS controller instances and higher-level client drivers, multiplexes one active client per device, and exposes basic register/status helpers.

## Important APIs/data structures
- Global registries: `kcs_bmc_devices` and `kcs_bmc_drivers`, protected by `kcs_bmc_lock`.
- Device-facing helpers: `kcs_bmc_read_data()`, `kcs_bmc_write_data()`, `kcs_bmc_read_status()`, `kcs_bmc_write_status()`, `kcs_bmc_update_status()`.
- Client arbitration: `kcs_bmc_enable_device()` and `kcs_bmc_disable_device()`.
- Registration hooks: `kcs_bmc_add_device()`, `kcs_bmc_remove_device()`, `kcs_bmc_register_driver()`, `kcs_bmc_unregister_driver()`.
- Interrupt dispatch: `kcs_bmc_handle_event()`.

## Control flow
- Low-level hardware drivers create `struct kcs_bmc_device` objects and call `kcs_bmc_add_device()`.
- The broker stores the device, then calls every registered consumer driver's `add_device()` hook.
- A consumer opens the device by calling `kcs_bmc_enable_device()`, which installs the active client and enables IBF events.
- Incoming IRQs hit `kcs_bmc_handle_event()`, which forwards to the active client if one exists.
- Device/driver removal iterates the opposite registry and calls each `remove_device()` hook.

## Dependencies
- Shared type definitions from `kcs_bmc.h`, `kcs_bmc_device.h`, and `kcs_bmc_client.h`.
- Linux list, mutex, device, and module infrastructure.

## Integration points
- Sits between SoC-specific KCS hardware drivers and consumer drivers such as the IPMI char-device bridge or serio bridge.
- Leaves register access and IRQ masking to per-device ops tables.

## Risks
- The add/remove paths intentionally continue across driver errors, so partial registration states are possible.
- Only one client can be active on a channel at a time; misuse produces `-EBUSY`.
- Event masking policy is centralized here, so incorrect mask assumptions affect all consumers.

## Test/build signals
- Build signal is the set of exported symbols used by the companion KCS BMC files.
- Runtime signals include add/remove error logs per channel and observable `-EBUSY` behavior when clients contend.
