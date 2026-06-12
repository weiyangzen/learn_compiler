# Research: sources/linux/drivers/s390/char/sclp_cpi_sys.c

## Purpose
Implements the SCLP Control Program Identification sysfs interface and exported setter for system, sysplex, type, and level identity data.

## Important APIs/Data Structures
`struct cpi_evbuf` and `struct cpi_sccb` encode `EVTYP_CTLPROGIDENT` Write Event Data. Static identity fields hold eight-character system/sysplex/type names and a 64-bit level. Public API `sclp_cpi_set_data()` validates, stores, and sends identity data.

## Control Flow
Sysfs init creates `/sys/firmware/cpi` with attributes for fields and a write-only `set`. Stores validate characters and length, normalize to uppercase space-padded fields, and update state under `sclp_cpi_mutex`. Sending registers a temporary SCLP event sender, builds an SCCB, queues an async request with completion, waits, checks status and response `0x0020`, then unregisters.

## Dependencies
Depends on SCLP core, EBCDIC conversion, completions, sysfs/ksets, firmware kobject, user-visible attribute conventions, and DMA page allocation.

## Integration Points
Userspace configures identity through firmware sysfs. Kernel clients can call `sclp_cpi_set_data()` directly.

## Risks
Character policy is narrow: alnum plus `$@# ` only, max eight effective characters. The event sender is registered per request, so failure to unregister would block later mask use, but cleanup paths cover normal errors.

## Test/Build Signals
Build requires `sclp_cpi_sys.h` and SCLP ABI. Runtime signals are visible cpi attributes, accepted/rejected stores, SCLP request completion, and warnings on non-`0x0020` response.
