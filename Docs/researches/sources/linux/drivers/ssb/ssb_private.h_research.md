# Research: sources/linux/drivers/ssb/ssb_private.h

## Purpose
Defines the internal cross-file contract for the SSB subsystem. It declares host transport hooks, scan/SPROM helpers, core helpers, PM/freeze helpers, platform devices, PMU/watchdog functions, and compile-time stubs for disabled features.

## Important APIs/Data Structures
Key declarations include `ssb_pci_ops`, `ssb_pcmcia_ops`, `ssb_sdio_ops`, host initialization/exit helpers, `ssb_bus_scan()`, `ssb_iounmap()`, SPROM attribute helpers, `ssb_fill_sprom_with_fallback()`, `ssb_freeze_context`, watchdog setters, flash/platform-device declarations, and GPIO/extif/watchdog feature stubs.

## Control Flow
The header itself has no runtime flow, but it determines which call paths exist. Enabled configs expose external functions implemented in matching `.c` files; disabled configs compile into no-op or error-returning inline functions so common code can call feature hooks without heavy preprocessor branching.

## Dependencies
Includes public SSB headers, Linux type definitions, and BCM47xx watchdog declarations. Many declarations are guarded by kernel config symbols such as `CONFIG_SSB_PCIHOST`, `CONFIG_SSB_PCMCIAHOST`, `CONFIG_SSB_SDIOHOST`, and driver feature flags.

## Integration Points
This is the internal include used by SSB source files to coordinate transports, enumeration, SPROM support, chipcommon/extif services, watchdog integration, and optional bus drivers.

## Risks
Stub return values matter: disabled GPIO returns `-ENOTSUPP`, while many disabled host helpers return success, which can mask unsupported paths if callers do not also check bus type/config. Any signature drift between declarations and implementation breaks multiple SSB files.

## Test/Build Signals
No runtime test applies directly. Build signals are all SSB config combinations compiling with the appropriate externs or inline stubs selected.
