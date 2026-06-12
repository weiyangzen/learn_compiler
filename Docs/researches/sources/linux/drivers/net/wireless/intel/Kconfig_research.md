# Research: sources/linux/drivers/net/wireless/intel/Kconfig

## Purpose
This Kconfig file defines the top-level Intel wireless vendor menu and includes the Intel wireless driver family Kconfig files.

## Important APIs/Data Structures
`config WLAN_VENDOR_INTEL` is a boolean menu gate, defaults to `y`, and controls whether Intel wireless device questions are shown. The file sources `ipw2x00`, `iwlegacy`, and `iwlwifi` Kconfig files under the vendor guard.

## Control Flow
Kconfig first presents the vendor option. If `WLAN_VENDOR_INTEL` is enabled, it evaluates the sourced driver-family Kconfig files; if disabled, those prompts are skipped.

## Dependencies
It depends on the kernel Kconfig language and the existence of `drivers/net/wireless/intel/ipw2x00/Kconfig`, `iwlegacy/Kconfig`, and `iwlwifi/Kconfig`.

## Integration Points
The top-level wireless Kconfig includes this vendor file. Driver symbols such as `IPW2100`, `IPW2200`, `IWLEGACY`, and `IWLWIFI` are defined in the sourced files and consumed by Makefiles.

## Risks
Disabling the vendor gate hides all Intel wireless driver options without directly changing kernel code. Missing or renamed sourced Kconfig files break menu parsing. The default `y` keeps old behavior of showing Intel options unless explicitly hidden.

## Test/Build Signals
Run Kconfig menu generation with the vendor option enabled and disabled. Build tests should confirm Intel driver symbols are visible only under the gate and that selected symbols drive the matching Makefile entries.
