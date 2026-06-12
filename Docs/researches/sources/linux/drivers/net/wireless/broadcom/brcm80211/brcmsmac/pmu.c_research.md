# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pmu.c

## Purpose
This file implements small PMU helpers for brcmsmac silicon interface code. It reports chip-specific fast power-up delay values and measures the ALP clock frequency through chipcommon PMU registers when the hardware supports it.

## Important APIs/Data Structures
`si_pmu_fast_pwrup_delay(struct si_pub *sih)` returns a microsecond delay, defaulting to `PMU_MAX_TRANSITION_DLY` and using 3700 us for BCM43224, BCM43225, and BCM4313.

`si_pmu_measure_alpclk(struct si_pub *sih)` returns the measured ALP clock in kHz or zero when unsupported or unavailable. It uses `struct si_info`, `struct bcma_device`, chipcommon register offsets from `CHIPCREGOFFS`, and PMU constants such as `PST_EXTLPOAVAIL` and `PMU_XTALFREQ_REG_*`.

## Control Flow
The fast-power helper switches on `ai_get_chip_id` and returns the selected delay. The ALP measurement helper first rejects PMU revisions below 10. It then checks `pmustatus` for an external low-power oscillator, enables `pmu_xtalfreq` measurement, waits long enough to capture ILP ticks, reads the counter, disables measurement to save power, and converts the latched value into a rounded kHz result.

## Dependencies
The file depends on Linux delay and I/O helpers, BCMA chipcommon register access, `aiutils` chip and PMU revision helpers, `chipcommon.h` register layout, `soc.h`, `pub.h`, and `brcmu_utils.h`.

## Integration Points
AI/SI setup and power-management code use these helpers while bringing up Broadcom wireless cores. The ALP measurement feeds clock calculations; the fast power-up delay informs waits around PMU resource transitions.

## Risks
Register access assumes the chipcommon core pointer in `sii->icbus->drv_cc.core` is valid. Clock measurement returns zero for missing external LPO or old PMU revisions, so callers must handle unknown clocks. The rounding uses the fixed 32768 Hz external ILP assumption, so boards with a different reference would compute incorrect ALP values.

## Test/Build Signals
Build with brcmsmac and BCMA support. Runtime checks should cover BCM4313/43224/43225 delay selection, default delay on other chips, PMU revision below 10 returning zero, external-LPO absent returning zero, and realistic ALP kHz readings on hardware with `PST_EXTLPOAVAIL`.
