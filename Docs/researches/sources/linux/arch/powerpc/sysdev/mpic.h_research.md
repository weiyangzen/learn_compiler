# Research: sources/linux/arch/powerpc/sysdev/mpic.h

## Purpose
Declares the internal MPIC helper interfaces that connect `mpic.c` to optional MSI, PASEMI, and Freescale error-interrupt support.

## Important APIs/Data Structures
The header exposes `mpic_msi_reserve_hwirq()`, `mpic_msi_init_allocator()`, `mpic_u3msi_init()`, `mpic_pasemi_msi_init()`, `mpic_set_irq_type()`, `mpic_set_vector()`, `mpic_set_affinity()`, `mpic_reset_core()`, and Freescale error-interrupt hooks such as `mpic_map_error_int()`, `mpic_err_int_init()`, and `mpic_setup_error_int()`. Config-dependent inline stubs are supplied when MSI or Freescale support is not built.

## Control Flow
The header itself has no runtime flow, but its config guards decide whether callers bind to real implementations or inert stubs returning `-1`/`0`.

## Dependencies
Depends on the presence of `struct mpic`, IRQ types, cpumasks, and configuration symbols for PCI MSI, PASEMI, and `CONFIG_FSL_SOC`.

## Integration Points
This file is the internal contract between the main MPIC controller and optional feature files like `mpic_msi.c` and `mpic_u3msi.c`.

## Risks
Because many functions collapse to stubs under config guards, callers must handle "feature unavailable" returns correctly. Misaligned assumptions about which helper is active can compile successfully but fail functionally at runtime.

## Test/Build Signals
Build success across config combinations is the main signal. There are no tests in the header itself.
