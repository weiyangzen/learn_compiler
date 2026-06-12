# Research: sources/linux/arch/mips/lantiq/xway/sysctrl.c

## Purpose
- Implements XWAY-family PMU/CGU/EBU bring-up, device clock registration, PCI and USB clock programming, and SoC-specific static clock derivation across Amazon SE, Danube, AR9, VR9, AR10, and GRX390.

## Important APIs/Data Structures
- Global mappings `pmu_membase`, `ltq_cgu_membase`, and `ltq_ebu_membase` expose core register blocks.
- Exported legacy helpers `ltq_pmu_enable()` and `ltq_pmu_disable()` keep older drivers working during clkdev transition.
- Clock-backend helpers include `cgu_enable()`, `cgu_disable()`, `pmu_enable()`, `pmu_disable()`, `pci_enable()`, `pci_ext_enable()`, `pci_ext_disable()`, `clkout_enable()`, and the clk registration helpers `clkdev_add_pmu()`, `clkdev_add_cgu()`, `clkdev_add_pci()`, and `clkdev_add_clkout()`.
- `ltq_soc_init()` is the platform-wide entry point.

## Control Flow
- `ltq_soc_init()` locates PMU/CGU/EBU DT nodes, requests and maps their resources, and clears EBU flash write-protection before registering clocks.
- It first registers generic clocks shared across XWAY devices, then adjusts interface-register offsets for VR9 if needed, and conditionally adds PCI clock handling except on Amazon SE.
- A large compatible-string dispatch chooses static CPU/FPI/PPE rates and registers SoC-specific USB, PHY, switch, PCIe, SDIO, DEU, MEI, GPIO clock, and analog power-domain clocks.
- Finally `usb_set_clock()` writes SoC-specific interface-clock bits to steer USB clock sourcing.

## Dependencies
- Depends on DT compatible strings such as `lantiq,pmu-xway`, `lantiq,cgu-xway`, `lantiq,ebu-xway`, and many `of_machine_is_compatible()` checks.
- Uses the shared Lantiq `struct clk` model and the SoC-specific frequency calculators in `xway/clk.c`.

## Integration Points
- This file is the hub for XWAY power/clock topology; most later peripheral probes depend on its clkdev registrations.
- The common Lantiq clock layer calls this before timer setup so the platform has stable CPU/FPI rate information.

## Risks
- It touches write-protect, PMU, CGU, USB, PCI, and PHY control bits across many SoCs, so regressions are broad and often board-specific.
- Incorrect `of_machine_is_compatible()` branching can produce a system that boots but wires the wrong clocks to critical peripherals.

## Test/Build Signals
- Build success depends on the large set of PMU bit definitions and helper prototypes staying consistent.
- Runtime signals are correct CPU clock reporting, working USB/PCI/PCIe/Ethernet/serial peripherals, and absence of PMU timeout panics.
