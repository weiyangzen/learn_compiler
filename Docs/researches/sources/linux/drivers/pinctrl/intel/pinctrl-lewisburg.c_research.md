# Research: sources/linux/drivers/pinctrl/intel/pinctrl-lewisburg.c

## Purpose

This file provides the Intel Lewisburg pinctrl/GPIO static descriptor. It describes Lewisburg PCH pins and fixed-size communities for the common Intel pinctrl/GPIO core.

## Important APIs/Data Structures

- `LBG_*` macros define the register offsets used by the common core.
- `LBG_COMMUNITY()` uses `INTEL_COMMUNITY_SIZE()` with fixed 32-pad GPP groups and four PAD_OWN registers per group.
- `lbg_pins` defines 247 pins across server/PCH signal groups including eSPI/SPI, SMBus, SATA, power management, NCSI/GBE, DFX/VISA, and JTAG-style signals.
- `lbg_communities` defines five communities over pin ranges `0-71`, `72-132`, `133-143`, `144-178`, and `179-246`. Community BAR numbering is `0`, `1`, `3`, `4`, and `5`.
- `lbg_soc_data` provides pins and communities only, with no named mux groups/functions.

## Control Flow

ACPI HID `INT3536` maps to `lbg_soc_data`. The platform driver calls `intel_pinctrl_probe_by_hid`, and the common Intel core generates fixed-size pad groups, maps resources, registers pinctrl/GPIO, and sets up interrupts. The file uses standard `module_platform_driver()` registration.

## Dependencies

The driver depends on `pinctrl-intel.h`, the shared Intel implementation, platform resources, ACPI matching, and PM helpers. It imports namespace `PINCTRL_INTEL`.

## Integration Points

Lewisburg integrates through fixed-size community metadata rather than explicit GPP tables. The core derives GPP entries from the community pin ranges and `gpp_size=32`. GPIO consumers rely on those generated ranges, and IRQ dispatch relies on generated GPP register numbers.

## Risks

The non-contiguous BAR numbering in `lbg_communities` must match firmware resources; assuming array index equals BAR number would be wrong. Fixed-size GPP generation depends on correct pin-range endpoints and `gpp_num_padown_regs`; any mismatch affects PAD_OWN addressing and GPIO ranges. No mux tables are provided, so the driver is primarily GPIO/pad configuration oriented.

## Test/Build Signals

Build should include the shared Intel core and confirm the `INT3536` ACPI table. Runtime checks should verify five community resources are available with the expected BAR numbers, 247 pins register, generated GPP ranges are no larger than 32 pads, GPIO interrupts work, and PM suspend/resume completes through `intel_pinctrl_pm_ops`.
