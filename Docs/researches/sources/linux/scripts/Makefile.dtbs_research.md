# Research: sources/linux/scripts/Makefile.dtbs

## Purpose
`Makefile.dtbs` builds device tree blobs, overlays, wrapped assembly objects, optional dtbs-list files, and schema validation hooks.

## Important APIs/data structures
It uses `dtb-y`, `dtb-`, `multi-dtb-y`, `real-dtb-y`, `base-dtb-y`, `DTC_FLAGS`, `DTC_INCLUDE`, `dtc_cpp_flags`, `cmd_dtc`, `cmd_fdtoverlay`, and `cmd_wrap_S_dtb`.

## Control flow
The file expands composite DTB definitions, warns about unapplied overlays, adds DTBs to always-built targets, optionally emits `dtbs-list`, preprocesses DTS files, invokes `dtc`, applies overlays with `fdtoverlay`, and wraps blobs in assembly for built-in use.

## Dependencies
It depends on `scripts/dtc/dtc`, `scripts/dtc/fdtoverlay`, host C preprocessor, devicetree binding schemas when `CHECK_DTBS` is enabled, and `Makefile.lib` helpers.

## Integration points
`Makefile.build` includes it when DTB targets are present or a dtbs list is needed.

## Risks
Dependency generation combines preprocessor and DTC dependency files; mistakes can break incremental rebuilds. Schema checking is non-fatal (`|| true`) for DTBs, so validation warnings may not fail builds.

## Test/build signals
Successful builds produce `.dtb`, `.dtbo`, optional `.dtb.S`/`.dtbo.S`, and `dtbs-list` outputs with `.cmd` dependency tracking.
