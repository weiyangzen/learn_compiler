# Research: sources/linux/drivers/memory/brcmstb_memc.c

## Purpose
This platform driver exposes DDR self-refresh power-down (SRPD) control for Broadcom STB memory controllers. It maps the controller register block, selects the SoC-specific SRPD configuration register offset from the OF match table, publishes sysfs attributes for the DDR clock frequency and SRPD timeout, and preserves SRPD state across system suspend/resume.

## Important APIs/Data Structures
`struct brcmstb_memc_data` stores the hardware-version SRPD register offset. `struct brcmstb_memc` holds the device, mapped controller base, configured timeout, reported frequency, and resolved offset. User ABI is `frequency` read-only and `srpd` read/write sysfs attributes. `brcmstb_memc_srpd_config()` validates the inactivity cycle count, sets `SRPD_EN` when nonzero, writes the register, and reads it back to flush the relaxed write.

## Control Flow
Probe allocates state, attaches driver data, gets match data, maps resource 0, reads `clock-frequency`, and creates the sysfs group. `srpd_store()` rejects changes on LPDDR4/LPDDR5 controllers, parses an unsigned timeout, and programs SRPD. Suspend clears only the enable bit when SRPD was active so firmware-managed memory users can access memory safely; resume restores the saved cycle count through the normal configuration path.

## Dependencies
The driver depends on platform device resources, OF compatible matching, MMIO accessors, sysfs device attributes, and simple dev PM ops. LPDDR4/LPDDR5 detection reads `REG_MEMC_CNTRLR_CONFIG` and compares against fixed encodings.

## Integration Points
Compatible strings select revisions `b.1.x`, `b.2.0`, `b.2.1`, or the generic default. Runtime integration is via sysfs on the memory-controller platform device and suspend/resume hooks in the platform driver.

## Risks
The sysfs timeout accepts raw controller cycles, so users can choose performance-sensitive values. LPDDR4/5 are deliberately protected from runtime timeout changes. Missing `clock-frequency` leaves the exported frequency as zero. The write/readback ordering assumes a read from the same register is sufficient to commit controller state.

## Test/Build Signals
Build coverage requires `CONFIG_MEMORY`-area platform driver support and Broadcom STB OF compatibles. Useful runtime signals are sysfs visibility, successful MMIO mapping, `frequency` content, `srpd` round-trips, and suspend/resume preserving the configured timeout.
