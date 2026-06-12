# Research: sources/linux/drivers/reset/reset-hsdk.c

## Purpose
This file implements reset pulses for the Synopsys HSDK development platform.

## Important APIs/data structures
`struct hsdk_rst` stores control and reset MMIO bases, a spinlock, and `reset_controller_dev`. `rst_map[]` maps reset IDs to CGU control bits. `hsdk_reset_ops` maps both `.reset` and `.deassert` to the same pulse operation.

## Control flow
Probe maps two MMIO resources, initializes a spinlock, exposes resets from `rst_map[]`, and registers the controller. A reset operation locks, writes the selected reset bit to the control register, starts an IP software reset pulse, and polls until hardware clears the reset bit.

## Dependencies
The driver depends on platform bus, OF matching, MMIO, atomic polling helpers, spinlocks, and reset-controller APIs.

## Integration points
The OF compatible is `snps,hsdk-reset`. Kconfig `RESET_HSDK` depends on `HAS_IOMEM` and HSDK or compile-test configuration.

## Risks
The same operation is used for deassert and reset, so consumers expecting a passive deassert may actually trigger a pulse. Manual `reset_controller_register()` is used.

## Test/build signals
Built by `CONFIG_RESET_HSDK`. Probe requires two MMIO resources and a compatible node; reset success depends on the hardware clearing `CGU_IP_SW_RESET_RESET`.
