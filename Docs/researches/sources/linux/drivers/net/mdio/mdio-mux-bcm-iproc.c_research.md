# Research: sources/linux/drivers/net/mdio/mdio-mux-bcm-iproc.c

## Purpose
Implements a Broadcom iProc MDIO mux controller that provides a parent `mii_bus` and child buses through the common MDIO mux framework.

## Important APIs/Data Structures
`struct iproc_mdiomux_desc` stores mux handle, MMIO base, device, parent bus, and optional core clock. It supplies C22/C45 bus operations through `start_miim_ops` and a mux switch function selecting internal/external bus IDs.

## Control Flow
Probe maps the register block, handles alignment compatibility, allocates a parent bus, enables optional core clock, registers the parent bus with all PHYs masked, initializes child mux buses with `mdio_mux_init`, and configures rate/scan control. Child operations call the parent bus callbacks, which program MIIM parameters, address, and control registers then poll done. Switch selects internal or external bus based on child `reg` value.

## Dependencies
Depends on MDIO mux core, OF MDIO, clocks, platform MMIO, iopoll, alignment helpers, and PHYLIB.

## Integration Points
Matched by `brcm,mdio-mux-iproc`. Child MDIO buses are defined under the mux node and forwarded through `mdio_mux.c`.

## Risks
Resource base alignment fallback mutates local resource expectations for legacy DTs. Clock enable/disable must bracket registration and PM transitions. The parent bus masks all PHYs because child buses own discovery.

## Test/Build Signals
Build under `CONFIG_MDIO_BUS_MUX_BCM_IPROC`. Runtime signals include parent bus registration, child bus creation, correct switch between internal/external IDs, C22/C45 reads, and restored config after resume.
