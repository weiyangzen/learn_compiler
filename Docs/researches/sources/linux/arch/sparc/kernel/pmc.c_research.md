# Research: sources/linux/arch/sparc/kernel/pmc.c

## Purpose
Implements the Power Management Controller driver for SPARCstation Voyager. Its only functional role in this file is to map the PMC register block and install a custom idle callback that requests low-power idle through the controller.

## Important APIs/data structures
- Global `regs` mapping and register helpers `pmc_readb()` / `pmc_writeb()`.
- `pmc_swift_idle()`: idle callback that sets the `PMC_IDLE_ON` bit, optionally toggling the AUXIO LED for debug.
- `pmc_probe()`: maps device registers and assigns `sparc_idle = pmc_swift_idle` unless `PMC_NO_IDLE` is compiled.
- OF match table `pmc_match` and `platform_driver pmc_driver`.

## Control flow
- `pmc_init()` registers the platform driver at `__initcall` time.
- On probe, the driver ioremaps the first resource, installs the idle hook, and logs initialization.
- During CPU idle, the global `sparc_idle` callback enters `pmc_swift_idle()`, which sets the PMC idle bit in hardware.

## Dependencies
- OF/platform driver infrastructure, SBus byte accessors, SPARC `sparc_idle` hook, AUXIO LED support, and the processor idle path in the rest of the architecture code.

## Integration points
- Matches OF node name `SUNW,pmc`.
- Integrates with the architecture-wide idle loop by replacing `sparc_idle`.

## Risks
- The file provides no unregister or restore path for `sparc_idle`.
- It assumes the first resource is the PMC register block and that a single idle bit is sufficient for power management.
- Debug/disable behavior is controlled by local compile-time macros rather than runtime policy.

## Test/build signals
- Probe prints `pmc: power management initialized`.
- Functional validation requires hardware that supports the PMC idle register and observable idle-power behavior.
