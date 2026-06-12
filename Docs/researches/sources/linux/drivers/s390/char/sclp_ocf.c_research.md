# Research: sources/linux/drivers/s390/char/sclp_ocf.c

## Purpose
Implements the SCLP OCF communication-parameters sysfs interface for HMC network and CPC name data.

## Important APIs/Data Structures
Stores ASCII `hmc_network` and EBCDIC `cpc_name` protected by `sclp_ocf_lock`. Registers `sclp_ocf_event` for `EVTYP_OCF`. Exports `sclp_ocf_cpc_name_copy()`.

## Control Flow
Init creates `/sys/firmware/ocf` attributes and registers an SCLP receiver. The receiver parses nested GDS vectors/subvectors for OCF blocks, copies network and CPC fields, converts network to ASCII, stores CPC in EBCDIC, and schedules a KOBJ_CHANGE uevent. Sysfs show methods expose converted text.

## Dependencies
Depends on SCLP GDS parsing helpers, EBCDIC conversion, sysfs/ksets, workqueues, spinlocks, firmware kobject, and SCLP event registration.

## Integration Points
Provides firmware OCF data to userspace and an exported CPC-name copy helper for kernel users that need the raw EBCDIC name.

## Risks
Length calculations use subvector lengths directly capped by local constants; malformed nested GDS data can cause ignored updates but should not overflow. CPC name is stored raw, so callers must know encoding.

## Test/Build Signals
Runtime signals include `/sys/firmware/ocf/cpc_name`, `/sys/firmware/ocf/hmc_network`, KOBJ_CHANGE after OCF events, and successful event mask registration.
