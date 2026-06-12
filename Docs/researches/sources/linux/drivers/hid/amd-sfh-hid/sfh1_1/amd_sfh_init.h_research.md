# Research: sources/linux/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_init.h

## Purpose
This header declares the SFH 1.1 initialization contract used by the PCI driver to select the newer AMD MP2 path.

## Important APIs/Data Structures
- `struct amd_sfh1_1_ops` contains `init` and `toggle_hpd` callbacks.
- `amd_sfh1_1_init()` is the main SFH 1.1 initialization entry point.
- `amd_sfh_toggle_hpd()` enables or disables the HPD sensor after initialization.
- `sfh1_1_ops` is a static callback table used as PCI `driver_data`.

## Control Flow
There is no runtime flow in the header. The PCI ID table points at `sfh1_1_ops`; probe detects non-null driver data and schedules SFH 1.1 initialization work instead of the legacy MP2 path.

## Dependencies
It includes `amd_sfh_common.h`, which supplies `struct amd_mp2_dev`. The callback definitions are implemented in `amd_sfh_init.c`.

## Integration Points
`amd_sfh_pcie.c` stores this ops table in `mp2->sfh1_1_ops`, calls `.init()`, and uses `.toggle_hpd()` from the HPD sysfs store path.

## Risks
Because `sfh1_1_ops` is defined in a header as `static const __maybe_unused`, include patterns must remain controlled to avoid confusion about per-translation-unit copies. The PCI table must keep pointing to the intended instance.

## Test/Build Signals
Compile coverage catches signature drift. Runtime coverage requires binding the MP2 1.1 PCI ID, following the SFH 1.1 probe path, and successfully toggling HPD through the sysfs attribute.
