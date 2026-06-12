# Research: sources/linux/drivers/gpu/drm/radeon/clearstate_cayman.h

## Purpose

`clearstate_cayman.h` provides static Cayman clear-state data for Radeon graphics context initialization or restoration. It describes register-value extents for context, clear, and control-constant sections in the common clear-state table format.

## Important APIs/Data Structures

- `SECT_CONTEXT_def_1` through `SECT_CONTEXT_def_7` are static `u32` arrays containing dense register values and explicit `HOLE` placeholders for Cayman context-register ranges.
- `SECT_CONTEXT_defs` maps those arrays to starting register indexes and register counts, beginning at `0x0000a000` and covering multiple discontinuous context extents.
- `SECT_CLEAR_def_1` contains three clear masks for sampler/resource/loop-bool clear registers and is exposed through `SECT_CLEAR_defs`.
- `SECT_CTRLCONST_def_1` contains control-constant defaults for base-vertex and start-instance locations and is exposed through `SECT_CTRLCONST_defs`.
- `cayman_cs_data` is the top-level sentinel-terminated `struct cs_section_def` table mapping extent lists to `SECT_CONTEXT`, `SECT_CLEAR`, and `SECT_CTRLCONST`.

## Control Flow

There is no executable control flow. Consumers iterate `cayman_cs_data` until `SECT_NONE`, then iterate each `cs_extent_def` until the `{ NULL, 0, 0 }` sentinel. For each extent, the consumer emits or loads `reg_count` values from `extent` starting at `reg_index`.

## Dependencies

The header includes `clearstate_defs.h` for `enum section_id`, `struct cs_extent_def`, and `struct cs_section_def`. It also assumes `u32` is visible from the including Radeon/kernel context. The register values are tied to Cayman context-register layout and command processor clear-state expectations.

## Integration Points

Graphics initialization, preamble, or clear-state code can include this header to provide a Cayman-specific default context state while using the same generic clear-state iterator used for other ASIC families. The `SECT_CLEAR` and `SECT_CTRLCONST` sections integrate with command processor clear-state behavior beyond ordinary context registers.

## Risks

The arrays are generated-style hardware data. A mismatched `reg_count`, missing sentinel, wrong base register index, or misplaced `HOLE` shifts all following register values and can corrupt GPU context state. The file uses generic symbol names such as `SECT_CONTEXT_def_1`, so it should not be included in the same translation unit as another header that defines the same names. Since arrays are `static const` in a header, each including translation unit receives a private copy.

## Test/Build Signals

Build validation requires `clearstate_defs.h` and `u32` to be available and no duplicate static-name conflicts in the translation unit. Runtime validation is indirect through Cayman graphics bring-up, clear-state/preamble execution, command stream stability, and correct default render state after context initialization.
