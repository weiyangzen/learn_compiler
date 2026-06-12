# Research: sources/linux/drivers/platform/x86/intel/pmc/spt.c

## Purpose
`spt.c` supplies Sunrise Point PMC platform data for older Skylake/Kaby Lake class systems. It defines MPHY, PLL, PPFEAR, LTR, and register-map information and includes a PCH detection fallback for Coffee Lake systems that look like Kaby Lake CPUs but use a Cannon Lake PCH.

## Important APIs/Data Structures
- `spt_pll_map` and `spt_mphy_map` decode older MPHY PLL and core lane status read through PMC message registers.
- `spt_pfear_map` and `ext_spt_pfear_map` label Sunrise Point PPFEAR power-gating bits.
- `spt_ltr_show_map` labels LTR registers and marks current/aggregated entries as non-ignoreable by position.
- `spt_reg_map` describes SPT offsets, MMIO length, PPFEAR bucket count, PM_CFG read-disable bit, VRIC1 offset, and LTR ignore bounds.
- `spt_pmc_pci_id` identifies the Sunrise Point PMC PCI device.
- `spt_pmc_dev` exposes `.init = spt_core_init`.

## Control Flow
`core.c` selects `spt_pmc_dev` for Skylake and Kaby Lake CPU models. `spt_core_init()` checks whether the SPT PMC PCI device is present. If it is not present, it assumes the Kaby Lake/Coffee Lake mismatch case and initializes with `cnp_pmc_dev`; otherwise it initializes with the local SPT map. The generic core then maps the primary PMC and creates debugfs entries based on the SPT capabilities.

## Dependencies
The file depends on PCI device lookup and `core.h`. It integrates with older PMC message registers via the common MPHY/PLL debugfs show paths in `core.c`.

## Integration Points
`spt_reg_map` enables the SPT-specific debugfs files `mphy_core_lanes_power_gating_status` and `pll_status`, which newer maps often omit. `spt_core_init()` can redirect to `cnp_pmc_dev`, linking this file directly to Cannon Lake platform data.

## Risks
The Coffee Lake fallback is heuristic: absence of the SPT PCI ID triggers CNP initialization. If PCI visibility changes, the wrong map could be selected. SPT XRAM reads depend on BIOS not setting PMC read-disable. Older message-register flows use timeouts and sleeps, so hardware response latency matters.

## Test/Build Signals
Build signal is compilation of the PMC core with SPT support. Runtime validation includes successful probe on Skylake/Kaby Lake, readable MPHY and PLL debugfs files when PMC read-disable is clear, and correct CNP fallback on Coffee Lake-style combinations.
