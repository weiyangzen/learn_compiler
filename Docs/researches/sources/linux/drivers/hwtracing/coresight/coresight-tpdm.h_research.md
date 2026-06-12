# Research: sources/linux/drivers/hwtracing/coresight/coresight-tpdm.h

## Purpose
This header defines TPDM register offsets, dataset capability bits, dataset configuration structures, sysfs attribute helper macros, and identification helpers for dynamic and static TPDM CoreSight source devices.

## Important APIs/Data Structures
Key register groups cover CMB/MCMB registers, DSB registers, integration test registers, and PERIPHIDR0 dataset bits. Important structures are `struct dsb_dataset`, `struct cmb_dataset`, `struct tpdm_drvdata`, and `struct tpdm_dataset_attribute`. Attribute macros generate per-index sysfs entries for DSB edge controls, pattern registers, trigger registers, masks, MSRs, and CMB equivalents. Inline helpers `coresight_device_is_tpdm()` and `coresight_is_static_tpdm()` identify TPDM CoreSight sources and MMIO-less static TPDMs.

## Control Flow
The header supplies constants and type contracts used by `coresight-tpdm.c`. The driver fills dataset structures from sysfs state, then uses register offsets and bit masks here to program hardware during enable. Attribute macros bind generated attributes to show/store functions implemented in the C file.

## Dependencies
The header depends on CoreSight device type definitions, Linux bit operations, and the C file’s show/store symbols for macro-generated sysfs attributes. It also assumes architectural register layout for Qualcomm TPDM DSB/CMB/MCMB subunits.

## Integration Points
It is included by both TPDM implementation and TPDA implementation. TPDA uses `struct tpdm_drvdata` presence fields and `coresight_device_is_tpdm()` while walking upstream graph connections. User-space integration is indirect through the many sysfs attributes generated from this header.

## Risks
Because the header encodes register maps and array sizes, mistakes propagate to sysfs bounds, hardware programming loops, and TPDA dataset discovery. Static inline TPDM detection depends on CoreSight subtype values, so future subtype changes would need synchronized updates. Attribute macro expansion is compact but can be difficult to audit for permission and handler mismatches.

## Test/Build Signals
Build signals include successful compilation of TPDM and TPDA together. Runtime signals include correct sysfs group visibility for DSB, CMB, and MCMB, proper per-index bounds behavior, and accurate static TPDM detection when a source lacks MMIO access.
