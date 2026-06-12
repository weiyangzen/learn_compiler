# Research: sources/linux/drivers/soc/fsl/dpio/dpio-driver.c

## Purpose
Implements the FSL MC bus driver for DPAA2 DPIO objects. It opens/configures DPIO MC objects, maps QBMan portal regions, creates `dpaa2_io` services, and wires interrupts to those services.

## Important APIs/Data Structures
`struct dpio_priv` stores the created `dpaa2_io`. `cpus_unused_mask` assigns one DPIO per CPU. SoC match tables guide stashing destination selection. Probe fills `struct dpaa2_io_desc` consumed by `dpaa2_io_create()`.

## Control Flow
Probe allocates an MC portal, opens and resets the DPIO, reads attributes, enables it, chooses a CPU, optionally sets stashing destination, maps CENA/CINH portal regions, allocates MC IRQs, creates the service object, and registers an IRQ handler. Remove tears down service, IRQs, CPU assignment, disables the object, closes it, and frees the MC portal.

## Dependencies
Depends on `linux/fsl/mc.h`, DPIO command APIs, QBMan portal APIs, SoC bus matching, IRQ affinity hints, and DPAA2 IO service creation.

## Integration Points
Registers as an `fsl_mc_driver` matching MC objects of type `dpio`. Its IRQ handler calls `dpaa2_io_irq()`, and its created service becomes available to other DPAA2 drivers through `dpio-service.c`.

## Risks
The driver fails when DPIO count exceeds CPU count. SoC stashing destination logic only knows selected QorIQ families. Region count changes select classic versus DDR-backed portal mappings, so resource ordering matters.

## Test/Build Signals
With `CONFIG_FSL_MC_DPIO`, MC bus enumeration should log DPIO probes. Interrupt activity should invoke `dpaa2_io_irq()`, and removal should free CPU slots for reprobe.
