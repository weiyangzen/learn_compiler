# Research: sources/linux/drivers/gpu/drm/radeon/clearstate_evergreen.h

## Purpose

`clearstate_evergreen.h` provides static Evergreen clear-state data for Radeon graphics context initialization or restoration. It exposes default context, clear, and control-constant register values in the generic clear-state section/extent format.

## Important APIs/Data Structures

- `SECT_CONTEXT_def_1` through `SECT_CONTEXT_def_7` are static `u32` arrays containing Evergreen context-register defaults and explicit `HOLE` placeholders.
- `SECT_CONTEXT_defs` maps the context arrays to starting register indexes and counts, including extents beginning at `0x0000a000`, `0x0000a1f5`, `0x0000a200`, `0x0000a23a`, `0x0000a29e`, `0x0000a2a5`, and `0x0000a2de`.
- `SECT_CLEAR_def_1` and `SECT_CLEAR_defs` provide clear masks for sampler/resource/loop-bool clear registers.
- `SECT_CTRLCONST_def_1` and `SECT_CTRLCONST_defs` provide defaults for base-vertex and start-instance control constants.
- `evergreen_cs_data` is the top-level sentinel-terminated `struct cs_section_def` table for `SECT_CONTEXT`, `SECT_CLEAR`, and `SECT_CTRLCONST`.

## Control Flow

There is no executable control flow. Common clear-state code walks `evergreen_cs_data`, then each section's extent list, emitting or loading `reg_count` values from each `extent` starting at `reg_index`. The final `{ NULL, SECT_NONE }` section entry and `{ NULL, 0, 0 }` extent entries define termination.

## Dependencies

Unlike the Cayman and CI headers in this group, this file does not include `clearstate_defs.h` itself; it assumes `struct cs_extent_def`, `struct cs_section_def`, and `enum section_id` are already visible. It also assumes `u32` is available. The data is tied to Evergreen graphics context and clear-state register layout.

## Integration Points

Evergreen graphics setup, preamble, or clear-state loading code can include this table to establish a known default context. The generic section/extent model allows the same loader shape as Cayman and CI while using Evergreen-specific register values and extents.

## Risks

The generic symbol names (`SECT_CONTEXT_def_*`, `SECT_CLEAR_defs`, and similar) can collide with sibling clear-state headers if included in the same translation unit. Because the file lacks its own include of `clearstate_defs.h`, include order matters. Register data is dense generated-style hardware content, so wrong counts, base indexes, or holes can corrupt later register programming. Header-level `static const` arrays duplicate data in each translation unit that includes the file.

## Test/Build Signals

Build validation requires prior visibility of the clear-state structures and `u32`, plus no same-translation-unit symbol collisions with other clear-state headers. Runtime validation is indirect through successful Evergreen graphics initialization, clear-state/preamble execution, stable command submission, and correct default rendering state.
