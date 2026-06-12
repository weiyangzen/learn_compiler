# Research: sources/linux/drivers/platform/x86/amd/pmc/pmc-quirks.c

## Purpose
`pmc-quirks.c` contains DMI-based platform workarounds for known AMD PMC S2Idle firmware issues, including spurious keyboard wakeups and systems requiring an NVMe SMI-handler skip on resume.

## Important APIs/Data Structures
The file defines `struct quirk_entry` with `s2idle_bug_mmio` and `spurious_8042` fields. The large `fwbug_list` DMI table maps affected systems to quirk entries. Public helpers are `amd_pmc_quirks_init()` and `amd_pmc_process_restore_quirks()`.

## Control Flow
`amd_pmc_quirks_init()` defaults Cezanne systems to disabling 8042 wakeup, then checks the DMI table and records any matching quirk in `dev->quirks`. `amd_pmc_process_restore_quirks()` runs during S2Idle restore and, when configured, calls `amd_pmc_skip_nvme_smi_handler()` to clear bit 0 at the quirk MMIO byte.

## Dependencies
It depends on DMI matching, IO memory mapping, muxed memory-region reservation, and FCH platform data constants.

## Integration Points
The core PMC driver calls quirk initialization during probe and restore processing during S2Idle resume. The 8042 flag is consumed by `pmc.c` suspend handling, while the MMIO quirk is applied directly here.

## Risks
DMI matches must be precise: overmatching can disable wake sources or alter firmware scratch registers on unaffected systems. MMIO writes are intentionally narrow but still touch platform firmware behavior.

## Test/Build Signals
Test signals include DMI table matching for listed systems, expected `disable_8042_wakeup` state, restore-time MMIO bit clearing only for `s2idle_bug_mmio` quirks, and no quirk activation on unmatched systems.
