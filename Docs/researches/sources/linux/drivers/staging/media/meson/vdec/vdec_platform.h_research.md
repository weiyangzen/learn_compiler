# Research: sources/linux/drivers/staging/media/meson/vdec/vdec_platform.h

## Purpose
This header defines the Meson VDEC platform descriptor contract and declares the platform instances exported by `vdec_platform.c`.

## Important APIs/Data Structures
- `enum vdec_revision` identifies GXBB, GXL, GXLX, GXM, G12A, and SM1 revisions.
- `struct vdec_platform` holds a format table pointer, format count, and revision enum.
- Extern declarations expose `vdec_platform_gxbb`, `vdec_platform_gxl`, `vdec_platform_gxlx`, `vdec_platform_gxm`, `vdec_platform_g12a`, and `vdec_platform_sm1`.

## Control Flow
There is no executable flow. Runtime behavior derives from consumers selecting a `struct vdec_platform` and branching on `revision`, notably in VDEC_HEVC power/clock handling.

## Dependencies
The header includes `vdec.h` and forward declares `struct amvdec_format`. It uses kernel `u32` and ordinary C enum semantics.

## Integration Points
Device match code and decode-engine code use this type to select format capabilities and revision-specific register sequences.

## Risks
Adding a revision requires synchronized updates in format tables, device match data, and all revision checks. The `num_formats` field is `const u32`, so consumers treat table size as immutable.

## Test/Build Signals
Build failures catch missing exported platform declarations or mismatched type definitions. Runtime format enumeration and revision-specific clock/power paths confirm the selected platform descriptor.
