# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/coex.h

## Purpose

This header defines Bluetooth coexistence command and notification ABI structures for configuring coexistence modes, enabled modules, reduced TX power, channel inhibition, and receiving coexistence profile feedback.

## Important APIs/data structures

- `enum iwl_bt_coex_lut_type`, `enum iwl_bt_coex_mode`, and `enum iwl_bt_coex_enabled_modules` describe coexistence policy.
- `struct iwl_bt_coex_cmd` sends base coexistence mode/module configuration.
- `struct iwl_bt_coex_reduced_txp_update_cmd` carries station-specific reduced-power enablement.
- `struct iwl_bt_coex_ci_cmd` configures primary/secondary channel inhibition bitmaps.
- `enum iwl_bt_activity_grading` and `enum iwl_bt_ci_compliance` classify firmware profile notifications.
- `struct iwl_bt_coex_prof_old_notif` and `struct iwl_bt_coex_profile_notif` are old and grouped notification layouts.

## Control flow

Callers select a coexistence mode and module mask, optionally update reduced TX power or channel inhibition, and parse firmware profile notifications to update coexistence decisions. Old legacy notification IDs and newer BT coexistence group subcommands coexist in the ABI.

## Dependencies

It depends on Linux `types.h` and `bitops.h`. Command IDs are cross-referenced from `commands.h`, and DVM/MVM coexistence logic supplies policy.

## Integration points

DVM uCode startup sends older Bluetooth priority/protection commands, while modern MVM paths use these grouped structures. Rate control, power limits, and channel selection can use profile feedback such as Wi-Fi loss estimates and BT activity grading.

## Risks

Coexistence data is tightly coupled to firmware expectations and radio topology. Wrong LUT, chain, band, or station encoding can reduce throughput or violate coexistence constraints. Old and new profile notification versions differ, so parsers must select the correct layout.

## Test/build signals

Build signals are successful command sender and notification parser compilation. Runtime signals include accepted BT config commands, sensible profile notifications under concurrent Bluetooth traffic, and no unexpected firmware errors when reduced TX power or CI updates are sent.
