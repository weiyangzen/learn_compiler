# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_check.h

## Purpose
This header is the compile-time layout verifier for `pvr_rogue_fwif.h`. It asserts byte offsets and total sizes for the main host/firmware ABI structures so that compiler, architecture, or source changes cannot silently alter the firmware contract.

## Important APIs/Data Structures
- `OFFSET_CHECK(type, member, offset)` wraps `static_assert(offsetof(...))` for individual fields.
- `SIZE_CHECK(type, size)` wraps `static_assert(sizeof(...))` for complete structures.
- Covered structures include trace buffers, firmware fault records, sysdata/osdata, HWR records, firmware memory and common contexts, CCB controls, KCCB/FWCCB packets, runtime config, compatibility checks, OS/system init blocks, GPU utilization buffers, freelists, HWRT data, and sync checkpoints.

## Control Flow
There is no runtime control flow. When `pvr_rogue_fwif.h` includes this file, the compiler evaluates every assertion. A mismatch aborts the build before any incompatible kernel object can be produced.

## Dependencies
It includes `<linux/build_bug.h>` and relies on all checked structure definitions already being visible from `pvr_rogue_fwif.h`. It uses `offsetof`, `sizeof`, and `static_assert`.

## Integration Points
The file is included at the end of `pvr_rogue_fwif.h`, making it part of every translation unit that consumes the main firmware interface. It protects the host/firmware ABI used by firmware boot setup, shared memory buffers, CCB command transport, recovery logs, and render target data.

## Risks
- The checks must be regenerated or manually updated whenever a firmware ABI layout intentionally changes.
- A checked layout can still be semantically wrong if enum values, bit meanings, or runtime allocation rules change without altering byte layout.
- Conditional fields in the defining header can make expected sizes depend on compile-time options; this file assumes the active configuration matches the asserted layout.

## Test/Build Signals
- The primary signal is a successful kernel compile with this header included.
- Any offset or size drift produces a static assertion failure naming the affected type or member.
- Runtime firmware interoperability remains necessary because these checks do not validate command semantics, only layout.
