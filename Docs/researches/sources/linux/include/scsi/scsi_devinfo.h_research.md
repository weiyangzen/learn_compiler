# Research: sources/linux/include/scsi/scsi_devinfo.h

## Purpose
`scsi_devinfo.h` defines blacklist/quirk flags for SCSI devices that need special midlayer behavior due to protocol deviations, unsafe commands, or discovery limitations.

## Important APIs/Data Structures
- `blist_flags_t` values include LUN scanning controls (`BLIST_NOLUN`, `BLIST_SPARSELUN`, `BLIST_NOREPORTLUN`), queueing restrictions (`BLIST_SINGLELUN`, `BLIST_NOTQ`), command limitations (`BLIST_NO_RSOC`, `BLIST_MAX_512`, `BLIST_MAX_1024`), VPD policies, DIF disabling, media-change behavior, and retry quirks.
- `__BLIST_LAST_USED`, `__BLIST_HIGH_UNUSED`, and `__BLIST_UNUSED_MASK` define masks for unused/reserved flag bits.

## Control Flow
This header does not implement behavior; the SCSI scanning and device-configuration paths apply these flags to `struct scsi_device::sdev_bflags`, then translate them into state, feature, and command-policy bits.

## Dependencies
The flags rely on the `blist_flags_t` typedef declared in `scsi_device.h` before use in core code. This header itself is a flag registry.

## Integration Points
The devinfo table and scanner consume these flags to tune LUN discovery, VPD reads, command support, queueing, media handling, and retry decisions for known-broken targets.

## Risks
Changing flag values is risky because device tables and module parameters may persist these bit positions. Deprecated or unused bits must remain reserved to avoid compatibility regressions. Overbroad quirks can hide device capabilities or reduce performance.

## Test/Build Signals
Build signals are simple inclusion checks. Runtime signals include quirked devices scanning safely, avoiding unsafe VPD/REPORT LUNS/RSOC paths, and applying retry or capacity workarounds only when expected.
