# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/regd.h

## Purpose
This header declares the MT7925 regulatory helper interface shared by PCIe, core registration code, and regulatory implementation files.

## Important APIs/Data Structures
It declares `mt7925_mcu_regd_update()`, `mt7925_regd_be_ctrl()`, `mt7925_regd_notifier()`, `mt7925_regd_clc_supported()`, `mt7925_regd_change()`, and `mt7925_regd_init()`. The signatures expose `mt792x_dev`, `mt792x_phy`, `wiphy`, `regulatory_request`, alpha2 country codes, and cfg80211 `environment_cap`.

## Control Flow
No code executes in this header. It enables other MT7925 files to initialize regulatory flags, respond to notifiers, process CLC/regulatory changes, and update MCU/channel/SAR state.

## Dependencies
It includes `mt7925.h`, inheriting mt76/mac80211/cfg80211 types and the MT7925 CLC/MCU declarations.

## Integration Points
The PCIe resume path references `mt7925_mcu_regd_update()`, device setup can register `mt7925_regd_notifier()`, and 11d/CLC handling can call `mt7925_regd_change()` and `mt7925_regd_init()`.

## Risks
This header is small, but signature changes ripple into PCIe resume, registration, and regulatory code. Including `mt7925.h` also makes it part of a broader include dependency graph.

## Test/Build Signals
The relevant signal is compile/link success for files using regulatory helpers. Runtime validation belongs mainly to `regd.c`: regulatory notifier invocation and successful MCU CLC update.
