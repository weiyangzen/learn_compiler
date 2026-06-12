# Research: sources/linux/arch/arm/probes/decode-thumb.c

## Purpose
This file implements Thumb and Thumb-2 instruction decoding for the ARM probe framework. It defines large table-driven classifiers for 16-bit and 32-bit Thumb encodings and exposes decode entry points used when probes must reason about Thumb instructions.

## Important APIs/data structures
- Major exported tables:
  - `probes_decode_thumb32_table[]`
  - `probes_decode_thumb16_table[]`
- Public decode entry points:
  - `thumb16_probes_decode_insn(...)`
  - `thumb32_probes_decode_insn(...)`
- The file uses many static `union decode_item` tables to break down the Thumb encoding space by leading bit patterns.
- Action classes referenced in the tables come from the enums declared in `decode-thumb.h`, for example `PROBES_T32_LDMSTM`, `PROBES_T32_BRANCH`, `PROBES_T16_POP`, and `PROBES_T16_IT`.

## Control flow
- Like the ARM decoder, this file is table-driven:
  1. the top-level 32-bit or 16-bit table selects a decode subtree using mask/value matches
  2. subtrees either reject, simulate, emulate, or apply custom handling for instruction families
  3. the public `thumb16_probes_decode_insn` and `thumb32_probes_decode_insn` functions delegate to the shared probe decode engine with the appropriate top-level table
- The tables carefully separate forbidden patterns from supported ones, especially around PC/SP usage constraints, load/store multiple operations, branches, IT blocks, and architecturally awkward encodings.
- Exported tables indicate that the decode data itself is a first-class artifact, not just a private implementation detail.

## Dependencies
- Depends on the shared decode framework from `decode.h`.
- Uses declarations and action enums from `decode-thumb.h`.
- Depends on kernel/module support for symbol export in test or probe-related builds.

## Integration points
- `decode-thumb.h` is the declaration partner for the public tables and decode entry points implemented here.
- The build system includes this file only for Thumb-2 kernel kprobe support, which matches its role as the Thumb-side decoder.
- The shared decode engine consumes the tables here in the same way it consumes ARM tables from `decode-arm.c`.

## Risks
- Thumb decoding is especially sensitive to overlapping encodings, so table order and mask specificity are critical.
- The file contains many rejection patterns that defend against unsafe probepoints involving `PC`, `SP`, or exceptional control flow; accidental broadening of supported matches would be risky.
- Supporting both 16-bit and 32-bit Thumb forms means subtle bugs can appear only for one encoding width.
- Because the file is mostly declarative tables, regressions can be hard to notice in code review unless tests exercise the exact bit patterns involved.

## Test/build signals
- Build confidence comes from successful symbol generation for both exported tables and the decode entry points.
- Important tests include:
  - representative decoding across major Thumb-16 and Thumb-32 instruction families
  - correct rejection of unsafe encodings
  - distinction between simulate, emulate, and custom paths
  - correct handling of IT-related instruction restrictions
- The `EXPORT_SYMBOL_GPL` declarations for both top-level tables strongly suggest decoder test modules rely on direct access.
