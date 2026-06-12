# Research: sources/linux/drivers/irqchip/irq-gic-v5-iwb.c

## Purpose
This file implements the GICv5 Interrupt Wire Bridge, which converts wired interrupt inputs into MSI-like allocations backed by a parent MSI domain. It controls wire enable state, trigger mode, and platform/ACPI probe for IWB frames.

## Important APIs/Data Structures
`struct gicv5_iwb_chip_data` stores the IWB MMIO base and number of wire-enable registers. The driver uses the `iwb_msi_template` `msi_domain_template` to provide irqchip callbacks, fixed message-data allocation, MSI translation, and device-domain creation. Helpers `iwb_readl_relaxed()`, `iwb_writel_relaxed()`, and `gicv5_iwb_wait_for_wenabler()` wrap register access and operation completion waits.

## Control Flow
Probe maps the first memory resource, initializes `gicv5_iwb_chip_data`, checks `IWB_CR0` to ensure firmware enabled the bridge, derives the number of wires from `IWB_IDR0`, disables all wire-enable bits, waits for idle state, and creates a device MSI domain. Per-IRQ enable first enables the physical wire and then enables the parent IRQ; disable reverses that by disabling the wire and parent. Type setting updates `IWB_WTMR` bits to select edge or level behavior.

## Dependencies
The driver depends on GICv5 IWB register definitions and wait helpers from `arm-gic-v5.h`, generic MSI device-domain APIs, OF/ACPI platform matching, platform resources, and parent MSI support created elsewhere in the GICv5 stack.

## Integration Points
The `DOMAIN_BUS_WIRED_TO_MSI` template lets firmware-described wired interrupts allocate through MSI infrastructure. OF uses `arm,gic-v5-iwb`; ACPI uses `ARMH0003`. ACPI GSI encoding extracts the IWB wire number with `GICV5_GSI_IWB_WIRE`, tying this driver to GICv5 ACPI GSI routing.

## Risks
The bridge must already be enabled by firmware; otherwise probe fails. Register index checks prevent out-of-range wire access, but invalid firmware wire numbers still surface as allocation/type errors. `gicv5_iwb_write_msi_msg()` is intentionally empty, so correctness depends on the parent MSI path and fixed message data rather than device-visible message programming.

## Test/Build Signals
Build signals are successful compilation with GICv5, MSI, OF, and optional ACPI enabled. Runtime validation includes probe success, creation of a per-device MSI domain, correct level/edge programming through IRQ type changes, and no timeout from `GICV5_IWB_WENABLE_STATUSR`.
