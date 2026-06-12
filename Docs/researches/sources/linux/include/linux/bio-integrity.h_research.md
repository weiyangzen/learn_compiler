# Research: sources/linux/include/linux/bio-integrity.h

## Purpose
This header defines block-layer bio integrity payload support for protection information such as guard, reference tag, application tag, IP checksum, and filesystem-generated integrity metadata.

## Important APIs/Data Structures
`enum bip_flags` defines ownership, mapping, checking, and mempool state. `struct bio_integrity_payload` stores an integrity iterator, vector counts, flags, app tag, and integrity `bio_vec` array. APIs include `bio_integrity()`, `bio_integrity_flagged()`, seed get/set, allocation, page add, user/iter mapping, unmapping, preparation, advancing, trimming, cloning, buffer allocation/free, default setup, and filesystem integrity generate/verify helpers.

## Control Flow
When `CONFIG_BLK_DEV_INTEGRITY` is enabled, bios with `REQ_INTEGRITY` carry a payload that iterates separately from data. Mapping/prep functions attach metadata before submission, advance/trim follows data progress, and verify/generate runs around filesystem I/O. Disabled builds return stubs or errors.

## Dependencies
It depends on `linux/bio.h`, block request flags, `iov_iter`, `uio_meta`, pages, and optional block integrity configuration.

## Integration Points
Block devices with T10 PI/DIF/DIX, filesystems using metadata checks, bio clone/split paths, and user I/O metadata mapping use this header.

## Risks
Risks include payload/data iterator divergence, wrong seed sector, lost clone flags, unmapping user buffers incorrectly, and silently relying on stubs when integrity support is disabled.

## Test/Build Signals
Build both integrity-enabled and disabled configurations. Runtime signals include metadata generation/verification success, clone/trim correctness, user metadata map/unmap coverage, and expected `-EINVAL` stubs when disabled.
