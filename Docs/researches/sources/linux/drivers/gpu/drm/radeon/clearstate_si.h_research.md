# Research: sources/linux/drivers/gpu/drm/radeon/clearstate_si.h

## Purpose

This header provides the Southern Islands clear-state context register defaults used by the Radeon command stream initialization path. It is data-only: the file maps blocks of register reset values into `cs_extent_def` ranges and publishes them through a `cs_section_def` table for the `SECT_CONTEXT` section.

## Important APIs/Data Structures

- `si_SECT_CONTEXT_def_1` through `si_SECT_CONTEXT_def_7` are static `u32` arrays containing default context-register values. The comments beside each value name the intended hardware register or mark address gaps as `HOLE`.
- `si_SECT_CONTEXT_defs` is the extent table. Each entry pairs one default-value array with a starting context register address and a register count, then terminates with `{ NULL, 0, 0 }`.
- `si_cs_data` is the exported section table for this header's data. It binds `si_SECT_CONTEXT_defs` to `SECT_CONTEXT` and terminates with `{ NULL, SECT_NONE }`.
- The file includes `clearstate_defs.h`, which supplies `struct cs_extent_def`, `struct cs_section_def`, and section identifiers.

## Control Flow

There is no executable control flow in this file. Runtime users iterate the `si_cs_data` table, select the `SECT_CONTEXT` section, then iterate `si_SECT_CONTEXT_defs` until the null terminator. For each extent, the consumer writes or emits the array values at the provided base register address for the provided count.

The seven extents cover discontinuous SI context register ranges. Large zero-filled holes preserve register-address alignment, while explicit nonzero defaults set scissor bounds, viewport depth limits, masks, geometry shader ratios, edge rules, and other safe reset values.

## Dependencies

- Depends directly on `clearstate_defs.h`.
- Depends implicitly on Radeon/SI context-register numbering matching the hard-coded base addresses such as `0x0000a000`, `0x0000a0d8`, and `0x0000a2a5`.
- Requires `u32` to be defined before or through the included clearstate support headers in the consuming translation unit.

## Integration Points

- Integrated by SI clear-state setup code that includes this header and consumes `si_cs_data`.
- The extent format is shared with other clear-state headers, so consumers can process this SI data through the generic clear-state table walker.
- The values correspond to command stream context state rather than MMIO setup, so mistakes affect GPU state restoration/initialization rather than normal C control flow.

## Risks

- Array lengths must match the counts in `si_SECT_CONTEXT_defs`. Any missing or extra value shifts every following register default in that extent.
- `HOLE` entries are semantically important placeholders. Removing them would make later values target the wrong hardware registers.
- Nonzero defaults are hardware-sensitive. A value that looks arbitrary, such as a scissor limit or geometry ratio, may be required for safe command processor state.
- Because this is a header with `static const` definitions, including it in multiple translation units creates separate copies. That is expected only if the surrounding clear-state pattern includes it deliberately.

## Test/Build Signals

- Build signal: consumers must compile with `clearstate_defs.h` definitions visible and without duplicate external symbols, since all data here is `static`.
- Static review signal: each extent count should equal the number of values in its corresponding array, including holes.
- Runtime signal: SI-family GPU command submission should start from known context defaults without register misalignment, hangs, or rendering corruption after clear-state emission.
