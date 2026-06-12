# Research: sources/linux/drivers/bcma/driver_chipcommon_pmu.c

## Purpose

This file implements PMU and PLL support for BCMA ChipCommon. It handles PMU discovery, resource-mask programming, chip-specific PLL and clock calculations, chip-control workarounds, and spur-avoidance updates.

## Important APIs/Data Structures

- Low-level exported register helpers:
  - `bcma_chipco_pll_read()`
  - `bcma_chipco_pll_write()`
  - `bcma_chipco_pll_maskset()`
  - `bcma_chipco_chipctl_maskset()`
  - `bcma_chipco_regctl_maskset()`
- Lifecycle helpers:
  - `bcma_pmu_early_init()`
  - `bcma_pmu_init()`
- Clock helpers:
  - `bcma_pmu_get_alp_clock()`
  - `bcma_pmu_get_bus_clock()`
  - `bcma_pmu_get_cpu_clock()`
- Tuning helper:
  - `bcma_pmu_spuravoid_pllupdate()`
- Internally it uses chip-specific routines such as `bcma_pmu_xtalfreq()`, `bcma_pmu_pll_init()`, and `bcma_pmu_workarounds()`.

## Control Flow

- `bcma_pmu_early_init()` chooses the PMU core (separate AOB PMU core if present, else ChipCommon itself), reads PMU capabilities, and records the PMU revision.
- `bcma_pmu_init()` then configures PMU control bits, runs PLL initialization, programs minimum/maximum resource masks for supported chips, and applies known chip-specific workarounds.
- PLL helpers read or write indirect PMU PLL/chipctl/regctl windows by first programming an address register and then accessing the shared data register.
- Clock-query helpers branch heavily on `bus->chipinfo.id` and PMU revision to compute ALP, bus, and CPU frequencies from fixed tables or decoded PLL divisors.
- `bcma_pmu_spuravoid_pllupdate()` applies chip-specific PLL programming sequences based on the requested spur-avoidance mode and then triggers a PLL update.

## Dependencies

- Uses BCMA PMU and ChipCommon registers/constants extensively.
- Depends on bus chip ID/package/revision metadata filled by the BCMA scan path.
- Called from `driver_chipcommon.c` during early and full ChipCommon init.

## Integration Points

- Supplies clock values used by ChipCommon watchdog and serial initialization, and by the MIPS core clock query path.
- Programs chip-control workarounds that affect radio/PHY and board-level behavior on specific Broadcom chips.
- Acts as the PMU-facing backend for multiple exported BCMA helper APIs.

## Risks

- The file is highly chip-specific. Unsupported or newly added chip IDs fall back to warnings and defaults, which may keep the system limping along but can hide incorrect performance/power behavior.
- PLL programming sequences are hardware delicate; mistakes can destabilize clocks globally.
- Indirect register access requires strict ordering and flush reads, so seemingly small cleanups can break writes.

## Test/Build Signals

- Many exported symbols and cross-file consumers make this a central BCMA build component.
- Runtime signals include PMU revision debug logs, clock values inferred by downstream code, and warning messages when unknown chips fall back to defaults.
