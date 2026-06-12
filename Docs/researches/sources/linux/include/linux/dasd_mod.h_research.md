# Research: sources/linux/include/linux/dasd_mod.h

## Purpose
`dasd_mod.h` exposes a small DASD block-device helper interface to non-DASD code. Its only public function lets callers query DASD-specific information from a generic block disk.

## Important APIs/data structures
The header includes `asm/dasd.h` for `dasd_information2_t`, forward-declares `struct gendisk`, and declares `dasd_biodasdinfo(struct gendisk *disk, dasd_information2_t *info)`.

## Control flow
A caller with a `gendisk` passes storage for `dasd_information2_t`; the implementation fills architecture/device-specific DASD information and returns an integer status.

## Dependencies
It depends on the architecture DASD definition header and the block layer's `struct gendisk` type. No feature-gated fallback is provided here, so consumers must only call it where DASD support is available through the build.

## Integration points
The integration point is block-device introspection for IBM DASD devices. It bridges generic disk objects and DASD-specific metadata without exposing the internal DASD driver structures.

## Risks
The narrow API gives no local validation for whether a `gendisk` is a DASD disk; misuse must be caught by the implementation. Header consumers also need the right architecture support because `asm/dasd.h` is not portable to all configurations.

## Test/build signals
Build signal is successful compilation of DASD-aware block utilities or drivers including this header. Runtime signal is that `dasd_biodasdinfo()` returns expected status and populates `dasd_information2_t` for valid DASD disks while rejecting non-DASD or invalid disks.
