# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_shared_check.h

## Purpose
This header provides compile-time layout checks for the shared FWIF structures defined in `pvr_rogue_fwif_shared.h`. It protects the smallest common ABI layer used by userspace-visible command preparation, kernel patching, and firmware consumption.

## Important APIs/Data Structures
- `OFFSET_CHECK(type, member, offset)` validates member offsets.
- `SIZE_CHECK(type, size)` validates structure sizes.
- Checked structures include `rogue_fwif_dma_addr`, `rogue_fwif_ufo`, `rogue_fwif_cleanup_ctl`, `rogue_fwif_cccb_ctl`, geometry and CDM context-switch register blocks, static render/compute context state, `rogue_fwif_cmd_common`, and `rogue_fwif_cmd_geom_frag_shared`.

## Control Flow
There is no runtime flow. The file is included by `pvr_rogue_fwif_shared.h`, so every translation unit that consumes shared FWIF definitions evaluates the static assertions during compilation.

## Dependencies
It includes `<linux/build_bug.h>` and assumes all checked structures are already defined. It relies on `offsetof`, `sizeof`, and `static_assert`.

## Integration Points
The checks guard layouts used by `pvr_rogue_fwif_client.h` and `pvr_rogue_fwif.h`. They are especially important for the geometry/fragment shared command block and CCB control offsets, which are used by multiple ownership domains.

## Risks
- Layout checks do not validate queue semantics, synchronization values, or reset reason meanings.
- The asserted sizes must be updated only with matching firmware ABI changes.
- If a compiler option or architecture changes alignment behavior, this file will correctly fail the build, but the fix must preserve firmware compatibility rather than merely satisfying the local compiler.

## Test/Build Signals
- A successful kernel build with this header included is the direct signal.
- Static assertion failures identify exact layout drift.
- Runtime queue and context-switch tests remain necessary because layout correctness is only one part of the shared ABI.
