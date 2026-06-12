# Research: sources/linux/drivers/irqchip/irq-mbigen.c

## Purpose
This driver supports HiSilicon MBIGEN v2, which converts many wired interrupt pins into MSI events for an ITS/MSI parent. It creates per-device MSI domains for OF child nodes or ACPI devices and programs MBIGEN vector, type, and clear registers.

## Important APIs/Data Structures
`struct mbigen_device` stores the platform device and MMIO base. Address helper functions compute node offsets while avoiding the clear register aperture, vector register addresses, type register masks, and clear register masks. `mbigen_msi_template` defines the wired-to-MSI chip, MSI translation, and descriptor setup.

## Control Flow
`mbigen_device_probe()` maps the MBIGEN resource and creates domains from OF children or ACPI properties. OF mode instantiates interrupt-controller child devices and reads their `num-pins`; ACPI reads `num-pins` from device properties. Domain translation accepts two-cell specs, validates hwirq range and type, and stores the hwirq from the MSI descriptor cookie. EOI writes the clear register and then EOIs the parent. Type setting programs level-high or edge-rising mode. MSI message writes update the event ID field in the vector register while leaving the doorbell address encoded by hardware.

## Dependencies
It depends on MSI domain templates, OF/ACPI firmware nodes, platform resources, child platform device creation, and parent MSI infrastructure.

## Integration Points
The platform driver matches OF `"hisilicon,mbigen-v2"` and ACPI `"HISI0152"`. Child devices get `DOMAIN_BUS_WIRED_TO_MSI` interrupt domains via `msi_create_device_irq_domain()`.

## Risks
Reserved hwirqs below 64 and hwirqs above 1407 are rejected. The vector programming assumes doorbell addresses are pre-encoded in hardware. OF child creation failures can leave earlier child devices present without a full cleanup path.

## Test/Build Signals
Signals include OF and ACPI domain creation, correct `num-pins` sizing, valid hwirq/type translation, vector event ID programming, and clear-register writes on EOI.
