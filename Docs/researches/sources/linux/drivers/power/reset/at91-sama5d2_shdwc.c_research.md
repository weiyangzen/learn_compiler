# Research: sources/linux/drivers/power/reset/at91-sama5d2_shdwc.c

## Purpose
Implements the SAMA5D2-compatible AT91 shutdown controller, including wake-source reporting, wakeup input/debounce configuration, DDR low-power handling, and master-clock switching before poweroff.

## Important APIs/Data Structures
Key structures are `struct shdwc_reg_config`, `struct pmc_reg_config`, `struct ddrc_reg_config`, `struct reg_config`, and singleton `struct shdwc`. Important functions are `at91_wakeup_status`, `at91_poweroff`, `at91_shdwc_debouncer_value`, `at91_shdwc_get_wakeup_input`, `at91_shdwc_dt_configure`, and `at91_shdwc_probe`.

## Control Flow
Probe enforces a single instance, maps SHDWC registers, gets match-specific register layout, enables the slow clock, logs the prior wake source, programs debounce and wakeup inputs from device-tree children, maps the PMC, optionally maps MPDDRC for LPDDR2/LPDDR3, and assigns `pm_power_off`. The poweroff assembly powers down DDR when present, switches the master clock to slow clock, writes the keyed shutdown command, and loops forever.

## Dependencies
Depends on AT91 clocks, PMC register constants, OF node scanning, MMIO mapping, shutdown-controller registers, and DDR controller type definitions.

## Integration Points
Selected by `POWER_RESET_AT91_SAMA5D2_SHDWC`; it integrates through the global `pm_power_off` hook and device-tree wakeup input nodes. It shares conceptual behavior with the older AT91 poweroff driver but supports newer register layouts.

## Risks
Singleton global state prevents multiple instances. Manual `of_iomap` mappings require explicit unmap paths. Wrong DDR type detection or PMC offsets can make shutdown unreliable. Wakeup inputs outside the 16-bit mask are ignored with warnings.

## Test/Build Signals
Build under AT91 SoC configs. Runtime tests should validate wakeup source logging, debounce clamping, RTC/RTT and child wakeup input configuration, LPDDR poweroff behavior, and remove-time clearing of `pm_power_off` and wake registers.
