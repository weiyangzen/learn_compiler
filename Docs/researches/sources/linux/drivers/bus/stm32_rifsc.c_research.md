# Research: sources/linux/drivers/bus/stm32_rifsc.c

## Purpose

This file implements the STM32 RIFSC firewall controller driver, including access checks for peripheral and memory resources, optional semaphore acquisition for compartment-based access control, and a substantial debugfs dump facility for inspecting RIFSC state on supported SoCs.

## Important APIs/Data Structures

- `stm32_rifsc_grant_access()` is the central policy function. It validates security state, CID filtering, and optional semaphore-mode requirements for a requested firewall ID.
- `stm32_rifsc_release_access()` releases any semaphore state acquired during grant.
- `stm32_rif_acquire_semaphore()` and `stm32_rif_release_semaphore()` implement the semaphore-mode handshake on `RIFSC_RISC_PERx_SEMCR`.
- `struct stm32_firewall_controller` is populated at probe time and registered with the common firewall framework.
- Under `CONFIG_DEBUG_FS`, `struct rifsc_dbg_private` plus helper structs/functions build a human-readable dump of RISUP, RIMU, and RISAL configuration through `stm32_rifsc_conf_dump_show()`.

## Control Flow

- Probe allocates a firewall controller, maps the MMIO region, assigns controller callbacks and type flags, and reads `RIFSC_RISC_HWCFGR2` to derive the number of RISUP, RIMU, and RISAL entries.
- On STM32MP21, probe overrides the reported RISAL count to zero because the hardware register is known to be incorrect there.
- The controller is then registered via `stm32_firewall_controller_register()`, child nodes are pre-filtered via `stm32_firewall_populate_bus()`, optional debugfs state is registered, and allowed children are instantiated with `of_platform_populate()`.
- A grant request checks bounds, loads the shared security register and per-peripheral CID config register, denies secure peripherals, and either skips CID logic, validates static CID ownership, or enters semaphore mode.
- In semaphore mode, the code confirms CID1 is allowed in the semaphore write-lock mask, writes `SEMCR_MUTEX`, and verifies that CID1 actually acquired the semaphore.
- Release always calls `stm32_rif_release_semaphore()`, which writes the mutex bit again to free it when held.

## Dependencies

- STM32 firewall framework for controller registration and child filtering.
- MMIO and bitfield helpers for a dense register map.
- Optional debugfs/seq_file support for the configuration dump.
- OF compatible data to select the correct human-readable resource-name tables under debugfs.

## Integration Points

- Child devices under the RIFSC node are filtered before probe using the common firewall framework.
- Other drivers can refer to the registered controller through `access-controllers` phandles.
- Debug tooling integrates through a `stm32_firewall/rifsc` debugfs file that dumps peripheral, initiator, and memory-subregion access state.

## Risks

- Access policy combines several hardware concepts: secure/non-secure, CID filtering, and semaphore ownership. A misunderstanding in any layer can deny valid devices or grant access too broadly.
- Semaphore mode is stateful and race-sensitive by definition; the code explicitly allows another compartment to take the semaphore before a post-release check completes.
- Probe does not unregister the controller on later failures such as failed `of_platform_populate()`, so partial setup error handling is asymmetric.
- The large debug-name tables are compile-time data and can drift from hardware naming even when access logic still functions.

## Test/Build Signals

- Build signal: module registration through `module_platform_driver(stm32_rifsc_driver)` and optional debugfs support under `CONFIG_DEBUG_FS`.
- Runtime signal: successful probe should register the controller, optionally create the `stm32_firewall/rifsc` debugfs file, and populate allowed children.
- Policy signal: secure peripherals or peripherals owned by another CID should be denied; semaphore-enabled peripherals should only succeed when CID1 is permitted and the semaphore can be acquired.
- Debug signal: the debugfs dump is the most direct runtime verification that the driver’s understanding of RISUP/RIMU/RISAL counts and field decoding matches hardware.
