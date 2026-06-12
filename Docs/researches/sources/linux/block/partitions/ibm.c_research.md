# Research: sources/linux/block/partitions/ibm.c

## Purpose
Implements Linux block-partition probing for IBM DASD-style media on s390. It detects VOL1, LNX1, and CMS1 labels, translates ECKD/FBA geometry into sector ranges, and emits Linux partitions through the generic `parsed_partitions` interface.

## Important APIs/Data Structures
- `ibm_partition(struct parsed_partitions *state)`: top-level probe entry used by the partition scanner framework.
- `find_label()`: searches expected label sectors and decodes EBCDIC volume label identifiers.
- `find_vol1_partitions()`, `find_lnx1_partitions()`, `find_cms1_partitions()`: per-label partition constructors.
- `cchh2blk()` and `cchhb2blk()`: convert VTOC cylinder/head encodings into linear block addresses.
- `union label_t`: overlays `vtoc_volume_label_cdl`, `vtoc_volume_label_ldl`, and `vtoc_cms_label`.
- External DASD hooks: `dasd_biodasdinfo`, `getgeo`, `bdev_logical_block_size`, `bdev_nr_sectors`.

## Control Flow
`ibm_partition()` first requires a geometry callback, obtains block size and disk capacity, then optionally resolves `dasd_biodasdinfo` via `symbol_get`. It allocates geometry/info/label buffers, fills geometry with `getgeo()`, and asks `find_label()` to search one or more likely label locations depending on DASD metadata. If a label is found, the code dispatches by label type: VOL1 walks VTOC format 1/8 records and adds each dataset extent; LNX1 creates a single Linux partition after the label while reconciling large-volume metadata with runtime geometry; CMS1 also creates one partition but adjusts offset rules for minidisks and FBA special cases. If no valid label exists but DASD metadata says the device uses LDL formatting, the probe still claims the disk for compatibility and synthesizes a single partition after the label block.

## Dependencies
- Kernel block helpers from `check.h`: `read_part_sector()`, `put_partition()`, `put_dev_sector()`, `seq_buf_*`.
- s390 DASD interfaces from `<asm/dasd.h>`, `<linux/dasd_mod.h>`, and `<asm/vtoc.h>`.
- EBCDIC conversion via `<asm/ebcdic.h>`.
- Geometry from `<linux/hdreg.h>`.

## Integration Points
- Feeds partitions back to the common block partition framework by populating `state->parts`.
- Depends on device-specific `gendisk->fops->getgeo` and optional DASD driver support.
- Uses kernel log/partition buffer output to annotate partition detection strings such as `VOL1/...`, `LNX1/...`, and `(nonl)`.

## Risks
- Geometry-derived size reconciliation in `find_lnx1_partitions()` can only partially validate mislabeled media; if DASD runtime info is unavailable it may conservatively stop after claiming the device.
- `find_vol1_partitions()` trusts VTOC format traversal until encountering a non-format-1/8 record, so corrupted labels can prematurely stop enumeration or return `-1` on read failure.
- Backward-compatibility behavior intentionally claims some unlabeled LDL DASDs, which can mask malformed metadata as a successful probe.

## Test/Build Signals
- Build-time coupling is strong to s390/DASD headers and symbol export availability.
- Successful probing depends on runtime access to `getgeo()` and optionally `dasd_biodasdinfo`.
- The file exposes a single scanner entrypoint and has no local self-tests; regression signals come from partition discovery on DASD-formatted images and from boot/runtime logs.
