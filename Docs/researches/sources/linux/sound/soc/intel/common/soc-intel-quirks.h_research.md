# Research: sources/linux/sound/soc/intel/common/soc-intel-quirks.h

## Purpose

This header provides a shared Intel SoC quirk helper, mainly `soc_intel_is_byt_cr()`, so SST and SOF drivers can consistently distinguish Bay Trail CR-style platforms from other Bay Trail variants.

## Important APIs and Data Structures

- `soc_intel_is_byt_cr(struct platform_device *pdev)` is an inline helper available to callers.
- When `CONFIG_IOSF_MBI` is reachable, the helper uses DMI exceptions, IOSF MBI reads, and IRQ-resource fallback checks.
- `force_bytcr_table[]` identifies Lenovo Yoga Tablet 2 systems that need CR handling despite normal SoC detection.

## Control Flow

The helper first rejects non-Bay Trail systems. It then checks DMI-forced systems, reads the PUNIT `BIOS_CONFIG` PMIC bits through IOSF MBI when available, and finally falls back to IRQ resource shape if IRQ index 5 is absent.

## Dependencies

The active implementation depends on `linux/platform_data/x86/soc.h`, DMI, `asm/iosf_mbi.h`, and platform IRQ resources. Without reachable `CONFIG_IOSF_MBI`, it compiles to a constant `false` helper.

## Integration Points

Intel SST and SOF platform drivers use this helper to choose IRQ indexes and platform-specific Bay Trail behavior without duplicating detection logic.

## Risks

Hardware detection is heuristic and may be wrong on incomplete ACPI tables. The fallback based on missing IRQ index 5 is intentionally broad and could classify unusual non-CR boards as CR. The disabled stub changes behavior in builds without IOSF MBI.

## Test and Build Signals

Build signals differ by `CONFIG_IOSF_MBI`; active builds include DMI and IOSF references. Runtime signals are `dev_info()` or `dev_err()` messages reporting BYT-CR detection, IOSF unavailability, BIOS_CONFIG read failure, or IRQ fallback.
