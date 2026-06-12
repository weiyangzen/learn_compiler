# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/binary/interface/ia_css_binary.h

## Purpose
Declares binary modes, binary descriptors, resolved binary state, and public binary-selection/grid/shading APIs.

## Important APIs/Data Structures
Defines `IA_CSS_BINARY_MODE_*`, input-source constants, `ia_css_cas_binary_descr`, `ia_css_binary_descr`, and `ia_css_binary`. Public APIs initialize/uninitialize binary metadata, fill binary info, find a matching binary, get shading/grid info, query max VF width, destroy parameters, and retrieve ISP binaries.

## Control Flow
No executable flow. The descriptor captures requested pipeline constraints; `ia_css_binary` stores selected firmware info, frame infos, table dimensions, DVS data, metrics, and ISP parameter segments.

## Dependencies
Includes CSS type, stream/frame, metrics, fixed BDS, and ISP parameter headers.

## Integration Points
Central interface between pipe configuration, firmware binary metadata, ISP parameter allocation, and grid/table consumers.

## Risks
Many booleans in `ia_css_binary_descr` are matching constraints; omitted or inconsistent fields can select no binary. `ia_css_binary` owns parameter memory that must be destroyed.

## Test/Build Signals
Build catches signature drift. Runtime should cover binary init/find/fill/uninit, grid info, shading info, and parameter cleanup.
