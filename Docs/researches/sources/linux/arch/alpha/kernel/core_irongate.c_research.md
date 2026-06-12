# Research: sources/linux/arch/alpha/kernel/core_irongate.c

## Purpose
Implements Irongate/Albacore core-logic initialization, mapping rules, PCI error handling, and AGP support hooks.

## Important APIs/Data Structures
- Key callable entry points: `mk_conf_addr, irongate_read_config, irongate_write_config, irongate_pci_clr_err, albacore_init_arch, incorrectly, irongate_setup_agp, irongate_init_arch`.
- Important data structures: `pci_ops, percpu_struct, pci_controller, vm_struct`.
- Important macros/constants: `__EXTERN_INLINE, DEBUG_CONFIG, IRONGATE_3GB, GET_PAGE_DIR_OFF, GET_PAGE_DIR_IDX, GET_GATT_OFF, GET_GATT`.

## Control Flow
- Primary runtime entry points are `mk_conf_addr, irongate_read_config, irongate_write_config, irongate_pci_clr_err, albacore_init_arch, incorrectly`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.

## Dependencies
- Includes `asm/io.h`.
- Includes `asm/core_irongate.h`.
- Includes `linux/types.h`.
- Includes `linux/pci.h`.
- Includes `linux/sched.h`.
- Includes `linux/init.h`.
- Includes `linux/initrd.h`.
- Includes `linux/memblock.h`.

## Integration Points
- Installs behavior through the global `alpha_mv` machine-vector hooks, so other Alpha subsystems call into the selected chipset implementation indirectly.
- Connects to generic PCI probing via `struct pci_controller`, `struct pci_ops`, resource registration, and hose discovery.

## Risks
- Much of the behavior is compile-time encoded in macros such as `__EXTERN_INLINE, DEBUG_CONFIG, IRONGATE_3GB`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- Practical runtime signal is successful boot/probe on the matching Alpha platform, including PCI enumeration and clean machine-check handling.
