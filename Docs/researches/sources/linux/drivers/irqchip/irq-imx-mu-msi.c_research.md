# Research: sources/linux/drivers/irqchip/irq-imx-mu-msi.c

## Purpose
This file turns the Freescale/NXP Messaging Unit into a small MSI controller. It exposes four receive channels as MSI vectors and composes messages to the peer-side transmit registers.

## Important APIs/Data Structures
`struct imx_mu_dcfg` describes register offsets and MU version differences. `struct imx_mu_msi` stores lock, MSI domain, registers, MSI target physical address, used-channel bitmap, clock, and config. `imx_mu_msi_parent_chip` implements parent IRQ mask/unmask/ack/compose-msg callbacks. `imx_mu_msi_parent_ops` defines the generic MSI parent behavior.

## Control Flow
Probe maps processor-A registers, reads processor-B resource address for MSI writes, gets the parent IRQ, attaches both power domains, creates device links, initializes the MSI parent domain, enables runtime PM, and installs a chained handler. Allocation reserves one of four channels, maps it as an edge IRQ, and compose-msg returns the processor-B transmit-register address plus channel data. The chained handler reads receive status and dispatches each full receive channel through the MSI domain; ack reads the receive register.

## Dependencies
The driver depends on platform resources by name, clocks, runtime PM, power domains, chained IRQ helpers, generic MSI parent helpers, and MU register layouts for i.MX6SX, i.MX7ULP, and i.MX8ULP.

## Integration Points
The `IRQCHIP_PLATFORM_DRIVER` block matches `fsl,imx7ulp-mu-msi`, `fsl,imx6sx-mu-msi`, and `fsl,imx8ulp-mu-msi`. It creates a parent MSI irqdomain selected for platform MSI users via `DOMAIN_BUS_NEXUS` and `MATCH_PLATFORM_MSI`.

## Risks
Only four channels are available, so allocation can return `-ENOSPC`. Affinity is unsupported and returns `-EINVAL`. Error cleanup around power-domain links returns `-EINVAL` instead of original causes in some paths. Register bit layout differs by MU version, so config-table errors would break masking and status decoding.

## Test/Build Signals
Build requires MSI, PM domain, runtime PM, clock, and irqchip platform-driver support. Runtime signals include successful domain creation, MSI message addresses targeting processor-B transmit registers, receive-status dispatch for all four channels, and clock enable/disable through runtime PM.
