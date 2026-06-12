# Research: sources/linux/drivers/platform/x86/tuxedo/Kconfig

## Purpose
Defines the top-level Kconfig entry point for TUXEDO x86 platform drivers. This file does not declare a user-visible option itself; it includes the NB04-specific Kconfig subtree.

## Important APIs/Data Structures
The relevant construct is `source "drivers/platform/x86/tuxedo/nb04/Kconfig"`, which imports the actual driver configuration symbols from the `nb04` subdirectory.

## Control Flow
During Kconfig parsing, selecting the platform/x86 TUXEDO subtree causes this file to be read, which immediately delegates option definitions to `tuxedo/nb04/Kconfig`.

## Dependencies
No direct kernel feature dependencies are declared here. Dependencies are owned by the sourced NB04 Kconfig file.

## Integration Points
Integrates with the parent `drivers/platform/x86/Kconfig` menu by acting as the TUXEDO namespace bridge. It lets future TUXEDO driver families be grouped under one path.

## Risks
Because this file is only a source directive, the main risks are broken relative paths, missing inclusion from the parent Kconfig, or assuming this file itself enables code.

## Test/Build Signals
Kconfig validation should show the NB04 option under the platform x86 driver menu. A build with `CONFIG_TUXEDO_NB04_WMI_AB` enabled confirms the sourced file is reachable.
