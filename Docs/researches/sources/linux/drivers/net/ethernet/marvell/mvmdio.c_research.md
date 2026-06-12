# Research: sources/linux/drivers/net/ethernet/marvell/mvmdio.c

## Purpose

`mvmdio.c` implements the shared Marvell Orion/NETA MDIO controller driver. Several Marvell Ethernet MACs share one SMI/XSMI management interface, so this driver centralizes MDIO bus registration and serializes PHY register access through Linux's `mii_bus` abstraction. It supports Clause 22 SMI accesses and Clause 45 XSMI accesses, optional interrupt-driven completion, ACPI and Device Tree registration, multiple clocks, and XSMI MDC clock divider configuration.

The file is intentionally narrow: it does not transmit Ethernet packets. It provides the PHY-management bus consumed by Marvell Ethernet drivers such as `mv643xx_eth.c` and `mvneta.c`.

## Important APIs and Data Structures

- `struct orion_mdio_dev`: per-bus private state embedded behind `mii_bus->priv`. It holds the mapped register base, up to four clocks, optional error/completion IRQ number, and a wait queue used for interrupt-driven SMI completion.
- `enum orion_mdio_bus_type`: distinguishes `BUS_TYPE_SMI` for Clause 22 style access from `BUS_TYPE_XSMI` for Clause 45 access.
- `struct orion_mdio_ops`: currently just an `is_done()` callback so common wait logic can poll either SMI or XSMI busy bits.
- `orion_mdio_wait_ready()`: common completion helper. It uses `read_poll_timeout_atomic()` when no completion IRQ is available and `wait_event_timeout()` when the optional interrupt is present.
- SMI operations: `orion_mdio_smi_read()` and `orion_mdio_smi_write()` implement `mii_bus->read` and `mii_bus->write`.
- XSMI operations: `orion_mdio_xsmi_read_c45()` and `orion_mdio_xsmi_write_c45()` implement `mii_bus->read_c45` and `mii_bus->write_c45`.
- `orion_mdio_xsmi_set_mdc_freq()`: reads an optional `clock-frequency` property and programs the XSMI divider using the `mg_core_clk` rate.
- Platform driver entry points: `orion_mdio_probe()` and `orion_mdio_remove()`.

## Control Flow

Probe starts by reading match data to determine SMI or XSMI mode, obtains the MMIO resource, allocates a managed `mii_bus` with private `orion_mdio_dev` storage, and installs the correct read/write callbacks. It maps the SMI/XSMI register window, initializes the wait queue, then prepares clocks. Device Tree paths iterate up to four indexed clocks and warn if more are present; non-DT paths use an optional unnamed clock. XSMI Device Tree configurations may additionally set the MDC divider from `clock-frequency`.

The driver then obtains an optional IRQ. If present and the mapped resource is large enough for the error interrupt registers, it requests a shared IRQ, enables `MVMDIO_ERR_INT_SMI_DONE`, and uses the wait queue path for completion. If no IRQ is present, all MDIO transactions fall back to busy-bit polling. Finally it registers the bus through `acpi_mdiobus_register()` for ACPI firmware nodes or `of_mdiobus_register()` otherwise.

SMI reads wait until the controller is idle, write the PHY id, register number, and read opcode into the SMI management register, wait again for completion, verify `MVMDIO_SMI_READ_VALID`, and return the low 16 bits. SMI writes wait until idle, write PHY id, register number, write opcode, and value, then return after posting the transaction.

XSMI Clause 45 reads wait for idle, write the register address to `MVMDIO_XSMI_ADDR_REG`, issue a read command with PHY and device address in `MVMDIO_XSMI_MGNT_REG`, wait for completion, validate `MVMDIO_XSMI_READ_VALID`, and return the low 16 bits. XSMI writes are similar but issue the write opcode and value. The IRQ handler checks `MVMDIO_ERR_INT_CAUSE` for SMI done, clears the done bit by writing the complement mask, wakes waiters, and otherwise returns `IRQ_NONE`.

Remove disables the completion interrupt mask, unregisters the MDIO bus, disables/unprepares clocks, and drops clock references.

## Dependencies

- MDIO/PHY core: `struct mii_bus`, `devm_mdiobus_alloc_size()`, `of_mdiobus_register()`, `acpi_mdiobus_register()`, and PHY framework consumers.
- Platform and firmware APIs: platform resources/IRQs, `device_get_match_data()`, OF match tables, ACPI match tables, and device properties.
- Register I/O and polling: `readl()`, `writel()`, `read_poll_timeout_atomic()`, wait queues, jiffies conversion, and timeout handling.
- Clock framework: indexed OF clocks, optional unnamed clocks, `mg_core_clk` lookup for XSMI divider programming, and prepare/enable/disable/put operations.
- Interrupt framework: optional shared IRQ for management-completion notification.

## Integration Points

- Device Tree compatibles are `"marvell,orion-mdio"` for SMI and `"marvell,xmdio"` for XSMI. ACPI ids are `"MRVL0100"` and `"MRVL0101"`.
- The registered bus name is `"orion_mdio_bus"` and the bus id is `"<device-name>-mii"`. Older consumers in `mv643xx_eth.c` scan for ids such as `"orion-mdio-mii"`.
- `mvneta.c` normally reaches PHYs through phylink/OF PHY descriptions; the underlying MDIO provider can be this driver.
- The optional IRQ is described as an error interrupt but also signals SMI completion. If unavailable, the driver remains functional through polling.
- XSMI clock-frequency control depends on a firmware `clock-frequency` property and an OF clock named `"mg_core_clk"`.

## Risks

- The completion timeout is 1 ms. Slow hardware, broken clocks, or masked interrupts will surface as `-ETIMEDOUT` and repeated `"SMI busy"` errors.
- Interrupt-driven completion is only enabled when the MMIO resource covers the interrupt mask register. Incorrect resource sizes silently force polling after an error message.
- The Device Tree clock loop enables each clock without checking `clk_prepare_enable()` return values, so clock enable failure handling is limited.
- `orion_mdio_remove()` iterates all clock slots without the same `IS_ERR()` break used in probe cleanup; this relies on slots being valid or initialized in common probe outcomes.
- XSMI MDC divider programming only works with OF because it calls `of_clk_get_by_name()` through `bus->parent->of_node`. ACPI/non-OF systems ignore `clock-frequency`.
- Register field construction assumes caller-provided PHY/register/device values are in expected MDIO ranges; validation is mostly left to MDIO core call sites.

## Test and Build Signals

- Build signals include successful compilation with OF, ACPI, clock, interrupt, and MDIO/PHY core enabled.
- Probe tests should cover SMI and XSMI compatible strings, ACPI ids, absent IRQ fallback, present IRQ completion, short resource disabling IRQ mode, one or more clocks, and XSMI `clock-frequency` programming.
- Functional tests should run `mdiobus`/PHY discovery, Clause 22 reads/writes, Clause 45 reads/writes on XSMI hardware, timeout behavior with no responding PHY, and concurrent PHY accesses from multiple Ethernet ports.
- Integration tests should verify `mv643xx_eth` and `mvneta` can attach PHYs through this bus, link negotiation works, and suspend/remove paths do not leave clocks or interrupt masks enabled.
