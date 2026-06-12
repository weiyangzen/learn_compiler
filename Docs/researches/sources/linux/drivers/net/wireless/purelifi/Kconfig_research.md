# Research: sources/linux/drivers/net/wireless/purelifi/Kconfig

## Purpose
This Kconfig file introduces the pureLiFi wireless vendor menu and gates discovery of pureLiFi-specific driver options. It does not enable a driver directly; it controls whether the nested pureLiFi driver questions are visible.

## Important APIs/Data Structures
The only symbol is `WLAN_VENDOR_PURELIFI`, a boolean vendor selector defaulting to `y`. When enabled, it sources `drivers/net/wireless/purelifi/plfxlc/Kconfig`.

## Control Flow
Kconfig evaluation presents the vendor prompt, and if selected, includes the PLFXLC subdriver configuration. If the vendor selector is disabled, the PLFXLC option is not asked.

## Dependencies
There are no direct kernel subsystem dependencies in this file. Actual dependencies such as USB, cfg80211, and mac80211 are declared in the nested PLFXLC Kconfig.

## Integration Points
The file is integrated from the broader wireless drivers Kconfig tree. It pairs with `purelifi/Makefile`, which descends into the `plfxlc` directory only when `CONFIG_PLFXLC` is selected.

## Risks
Because the vendor symbol defaults to `y`, changing this default can hide PLFXLC in existing configurations. The prompt text intentionally describes vendor selection rather than module enablement, so downstream tooling should not treat `WLAN_VENDOR_PURELIFI` as a build artifact.

## Test/Build Signals
Menuconfig should show "pureLiFi devices" and, when enabled, the PLFXLC driver prompt. Build output should be unaffected by this symbol alone unless `CONFIG_PLFXLC` is selected.
