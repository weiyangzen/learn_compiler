# Research: sources/linux/drivers/platform/x86/tuxedo/Makefile

## Purpose
Provides the top-level build hook for TUXEDO platform x86 drivers. It unconditionally descends into the `nb04` subdirectory so that NB04 objects can be selected by their own Kconfig symbols.

## Important APIs/Data Structures
The key build statement is `obj-y += nb04/`, which tells kbuild to process `drivers/platform/x86/tuxedo/nb04/Makefile` as part of the platform/x86 build.

## Control Flow
When the parent platform/x86 Makefile includes the TUXEDO directory, kbuild evaluates this file and then evaluates the NB04 Makefile. Actual object emission remains conditional in the child Makefile.

## Dependencies
No direct source dependencies are declared here. The child directory and its `CONFIG_TUXEDO_NB04_WMI_AB` conditional control whether module objects are built.

## Integration Points
Connects the TUXEDO subtree to kbuild and makes `tuxedo/nb04` visible to the kernel build system.

## Risks
The unconditional `obj-y` descent is normal for subdirectories, but it requires the child Makefile to keep all object generation properly conditional. Removing this line would silently make NB04 config options ineffective.

## Test/Build Signals
With platform/x86 enabled, kbuild should enter `tuxedo/nb04`. Enabling `CONFIG_TUXEDO_NB04_WMI_AB=m` should produce the `tuxedo_nb04_wmi_ab` module through the child Makefile.
