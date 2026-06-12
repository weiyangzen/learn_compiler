# Research: sources/linux/drivers/pinctrl/intel/pinctrl-meteorlake.c

## Purpose

This file provides Intel Meteor Lake PCH pinctrl/GPIO descriptors for Meteor Lake-P and Meteor Lake-S variants. It feeds variant-specific pin and community data into the common Intel pinctrl core.

## Important APIs/Data Structures

- `MTL_P_*` and `MTL_S_*` register macros describe variant-specific PAD_OWN, PADCFGLOCK, HOSTSW_OWN, GPI_IS, and GPI_IE offsets.
- `MTL_P_COMMUNITY()` and `MTL_S_COMMUNITY()` wrap `INTEL_COMMUNITY_GPPS()`.
- `mtlp_pins`, `mtlp_community*_gpps`, and `mtlp_communities` describe Meteor Lake-P with 289 pins and five communities.
- `mtls_pins`, `mtls_community*_gpps`, and `mtls_communities` describe Meteor Lake-S with 148 pins and three communities.
- `mtlp_soc_data` and `mtls_soc_data` are separate `intel_pinctrl_soc_data` descriptors.
- The ACPI table maps `INTC105E` and `INTC1083` to Meteor Lake-P, and `INTC1082` to Meteor Lake-S.

## Control Flow

The platform driver uses `intel_pinctrl_probe_by_hid`, so ACPI match data directly selects the P or S descriptor. The common Intel core maps community BARs, derives hardware features, registers pinctrl and GPIO, and installs IRQ/PM handling. Module registration uses `module_platform_driver()`.

## Dependencies

The file depends on `pinctrl-intel.h`, ACPI/platform infrastructure, and `intel_pinctrl_pm_ops`. It imports `PINCTRL_INTEL`. No local pinmux group/function tables are present.

## Integration Points

The main integration point is ACPI HID variant selection. GPIO consumers see explicit GPIO bases from each GPP table, which are often aligned to 32-wide blocks rather than pin numbers. Meteor Lake-P and S use different register offsets, so the variant-specific community macro is part of the hardware contract.

## Risks

Using the wrong ACPI ID or descriptor would combine the wrong pin list, community ranges, and register offsets. GPIO base mapping is dense but not always equal to pin base; mistakes would break gpiochip offsets and IRQ dispatch. The file has no mux functions, so named peripheral muxing is not exposed here. Future edits must preserve the distinction between Meteor Lake-P and Meteor Lake-S register layouts.

## Test/Build Signals

Build should validate all three ACPI IDs and namespace imports. Runtime checks should bind each variant, confirm pin counts of 289 for P and 148 for S, verify all community resources map, test GPIO ranges and IRQs across low and high GPIO bases, and confirm PM suspend/resume uses the generic Intel path.
