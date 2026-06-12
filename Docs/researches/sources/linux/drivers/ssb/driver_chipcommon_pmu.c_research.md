# Research: sources/linux/drivers/ssb/driver_chipcommon_pmu.c

## Purpose
This file implements ChipCommon PMU initialization and PMU-specific clock, PLL, resource, LDO, and spur-avoidance handling for selected Broadcom SSB chipsets.

## Important APIs/Data Structures
Important tables include `pmu0_plltab`, `pmu1_plltab`, resource up/down tables, and resource dependency tables for BCM4328 and BCM4325 variants. Important APIs include `ssb_pmu_init()`, `ssb_pmu_set_ldo_voltage()`, `ssb_pmu_set_ldo_paref()`, `ssb_pmu_get_alp_clock()`, `ssb_pmu_get_cpu_clock()`, `ssb_pmu_get_controlclock()`, and `ssb_pmu_spuravoid_pllupdate()`.

## Control Flow
`ssb_pmu_init()` exits if ChipCommon has no PMU, reads PMU capabilities, adjusts the no-ILP-on-wakeup bit by PMU revision, initializes PLL state, and applies resource masks/dependencies. PLL initialization selects PMU0 or PMU1 programming based on chip ID and optional BCM47xx NVRAM `xtalfreq`. Resource initialization writes chip-specific min/max masks and table entries. LDO and spur-avoidance helpers later perform targeted PMU register-control or PLL-control updates.

## Dependencies
The file depends on ChipCommon register accessors, SSB PMU register definitions, delay helpers, export support, and optionally BCM47xx NVRAM. It is used by `driver_chipcommon.c` during ChipCommon initialization.

## Integration Points
ChipCommon uses this file to get ALP/control clocks, PMU watchdog timing assumptions, and PMU-managed clock behavior. Wireless and board code can call exported LDO and spur-avoidance helpers. MIPS and bus clock paths use the PMU clock query functions where PMU capability is present.

## Risks
Many chip IDs have explicit programming while unknown chips only log errors and leave defaults. PLL changes wait for HT clock state and can leave hardware misclocked if crystal frequency detection is wrong. Some helpers use `BUG_ON()` for missing table entries, so invalid PMU control values can be fatal. Resource masks and dependencies are chip-specific and easy to regress when adding devices.

## Test/Build Signals
Build with `CONFIG_SSB`; optional BCM47xx NVRAM paths require `CONFIG_BCM47XX`. Runtime checks should include BCM4312, BCM4325, BCM4328, BCM5354, BCM4322, and 43222 paths, LDO control exports, spur-avoidance switching, PMU clock query return values, and absence of unexpected `ERROR: PMU ... unknown` logs on supported boards.
