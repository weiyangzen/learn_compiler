# Research: sources/linux/drivers/soc/dove/pmu.c

## Purpose
Implements Marvell Dove PMU support for resets, generic power domains, and the PMU interrupt controller in both legacy board-data and device-tree flows.

## Important APIs/Data Structures
`struct pmu_data` owns PMC/PMU bases, lock, IRQ domain, and optional reset controller. `struct pmu_domain` wraps `generic_pm_domain` with power/reset/isolation masks. Reset ops manipulate `PMC_SW_RST`; domain ops manipulate `PMU_PWR`, `PMU_ISO`, and reset bits.

## Control Flow
Power-off enables isolation, asserts reset, then powers down. Power-on powers up, releases reset, then disables isolation. `dove_init_pmu()` maps DT resources, registers reset support, parses child domain masks and reset phandles, registers genpd providers, then installs a chained IRQ handler if an interrupt is present. `dove_init_pmu_legacy()` performs equivalent setup from platform initdata.

## Dependencies
Depends on OF address/IRQ parsing, irqdomain/generic-chip infrastructure, reset controller support when configured, and generic PM domains.

## Integration Points
DT child domains become power-domain providers. The reset controller is available through `#reset-cells`. The PMU interrupt domain maps seven hardware interrupts under the parent IRQ.

## Risks
The PMU IRQ cause register is read/write rather than write-one-to-clear, and the code notes there is no fully race-free clear sequence. Missing `domains` DT child silently prevents useful domain setup. Allocated domain structures are not freed after registration by design.

## Test/Build Signals
Device-tree boot should expose PM domains and reset controls for Dove VPU/GPU-style children. IRQ tests should confirm child PMU interrupts dispatch through the chained handler.
