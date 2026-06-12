# Research: sources/linux/arch/powerpc/platforms/pseries/setup.c

## Purpose
This is the main pseries platform setup file. It probes the machine type, initializes low-level firmware/NMI state, selects interrupt and idle mechanisms, discovers PHBs, configures security mitigations and CMO state, wires machine-descriptor callbacks, and provides several platform utility hooks such as power-off, debug-register setup, and exception-mode changes.

## Important APIs/Data Structures
- Machine bring-up entry points: `pSeries_probe()`, `pSeries_setup_arch()`, `pseries_init()`, and `define_machine(pseries)`.
- Low-level setup helpers: `fwnmi_init()`, `pseries_init_irq()`, `pSeries_discover_phbs()`, `pSeries_cmo_feature_init()`, and `pseries_setup_security_mitigations()`.
- Runtime hooks exported through `ppc_md`: idle, PMCs, PCI root-bridge prepare/fixups, DABR/DAWR operations, panic, power-off, and exception handlers.
- Shared global state such as `shared_processor`, `CMO_*`, `pseries_security_flavor`, and `dtl_cache`.

## Control Flow
`pSeries_probe()` verifies the platform is a supported CHRP pseries machine, sets `pm_power_off`, and calls `pseries_init()` for early platform setup. `pSeries_setup_arch()` then performs the bulk of boot-time work: initializes SMP and CPU hotplug hooks, sets up firmware-assisted NMI buffers, configures security mitigations from hypervisor CPU characteristics, enables PCI probe mode and host-bridge discovery, initializes NVRAM/VPA/shared-processor state, selects the idle function, and installs PCI fixup callbacks and RNG support. Additional initcalls handle the watchdog, panel progress output, and dispatch-log slab cache. The machine descriptor published at the end binds all of these pieces into the architecture core.

## Dependencies
This file depends on almost every pseries-facing subsystem: RTAS, hypervisor calls, OF/PCI, SMP, security mitigation helpers, NVRAM, console, hotplug, DTL accounting, RNG, SVM, and DLPAR. It also consumes the PAPR sysparm layer for CMO parsing and the PCI helper code in sibling files.

## Integration Points
The strongest integration point is `define_machine(pseries)`, which hands architecture callbacks to the powerpc core. Secondary integration points include the OF reconfiguration notifier used to maintain `pci_dn` data, the shared-processor static key consumed by scheduler/time-accounting code, and many `ppc_md` hook assignments that redirect generic architecture behavior into pseries-specific implementations.

## Risks
Because it owns platform orchestration, ordering matters everywhere: FWNMI buffers must exist before machine checks, PHBs must be discovered before late PCI use, and security features may be recomputed after migration. Several paths make firmware assumptions that are fatal if violated, such as radix requirements or FWNMI buffer allocations below RMA. There is also a lot of conditional behavior based on firmware features and config options, which makes regression surface large.

## Test/Build Signals
Build signals are abundant: multiple pseries initcalls, exported symbols, and the final machine descriptor. Runtime signals include progress strings, info/warn logs for security or relocation mode setup, successful PHB discovery, and visible effects such as installed power-off behavior, RNG hook presence, and PCI/interrupt controller selection. Validation is effectively full-system boot on pseries or PowerVM across different feature combinations.
