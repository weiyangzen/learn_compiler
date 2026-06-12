# Research: sources/linux/drivers/mfd/ls2k-bmc-core.c

## Purpose
`ls2k-bmc-core.c` is the Loongson-2K BMC PCI MFD core. It exposes a framebuffer and five IPMI KCS-style regions, and it also handles BMC reset recovery by restoring PCI/PCIe configuration state.

## Important APIs/Data Structures
`ls2k_bmc_cells` declares one `simple-framebuffer` cell and five `ls2k-ipmi-si` cells with BAR-relative memory resources. `struct ls2k_bmc_pci_data` and `struct ls2k_bmc_bridge_pci_data` snapshot BMC and parent bridge PCI config registers. `struct ls2k_bmc_ddata` stores the snapshots and reset work item.

## Control Flow
Probe enables the PCI device, allocates driver data, initializes reset recovery, parses display mode data from BAR0, removes conflicting firmware framebuffers, and registers all MFD cells relative to BAR0. Reset interrupts schedule work that calls `stop_machine()` to clear risky bridge BARs, wait for reset progress, restore parent/BMC config, retrain PCIe, wait for firmware/DDR readiness, and refresh the display console.

## Dependencies
The driver depends on PCI, ACPI GSI registration, raw MMIO to Loongson GPIO registers, `stop_machine()`, aperture helpers, simplefb platform data, and VT console helpers when enabled.

## Integration Points
It converts one PCI function into framebuffer and IPMI platform devices. It integrates with firmware-provided video mode text stored in BAR0 and uses a GPIO watchdog interrupt plus PCIe IRQ to detect BMC reset.

## Risks
The reset path is hardware-specific, uses polling and long delays, and intentionally stops other CPUs while PCIe access is unsafe. `ls2k_bmc_parse_mode()` trusts a BAR-resident mode string format. Static cell resource offsets are used relative to BAR0.

## Test/Build Signals
Build needs Loongson PCI platform support, MFD, simplefb/simpledrm consumers, and IPMI child support. Runtime signals include valid BAR0, parsed mode, interrupt requests for PCIe/GPIO, absence of firmware framebuffer conflicts, and successful PCIe retraining after BMC reset.
