# Research: sources/linux/arch/arm/probes/decode-thumb.h

## Purpose
This header defines the public interface for Thumb probe decoding, including condition/IT-state helpers, semantic action enums for Thumb-16 and Thumb-32 instructions, exported top-level decode tables, and decode entry points.

## Important APIs/data structures
- IT-state helpers:
  - `in_it_block(cpsr)`
  - `current_cond(cpsr)`
- `enum probes_t32_action` classifies Thumb-32 decode outcomes such as load/store multiple, branches, test/compare, logical/data-processing groups, literal loads, media/reverse, multiply families, and more.
- `enum probes_t16_action` classifies Thumb-16 outcomes such as stack adjustment, CBZ, push/pop, IT, hi-register ops, load/store families, and branches.
- Public tables:
  - `extern const union decode_item probes_decode_thumb32_table[];`
  - `extern const union decode_item probes_decode_thumb16_table[];`
- Public decoders:
  - `thumb16_probes_decode_insn(...)`
  - `thumb32_probes_decode_insn(...)`

## Control flow
- The IT-state macros provide a lightweight control decision for callers or handlers that need to know whether conditional execution is currently controlled by an IT block.
- The two action enums let the shared probe framework index action arrays separately for Thumb-16 and Thumb-32 decode results.
- The public decode functions are the intended runtime entry points; the exported tables support table-driven testing and integration with the generic decoder core.

## Dependencies
- Includes `decode.h` for shared decode framework types.
- Depends on CPSR layout conventions for the IT-state macros.
- Implemented by `decode-thumb.c`.

## Integration points
- This header is the Thumb-side equivalent of `decode-arm.h`.
- `decode-thumb.c` uses the enums and fulfills the declarations here.
- The IT-state macros integrate Thumb decode logic with runtime execution-state handling, which matters for probes placed inside IT blocks.

## Risks
- Enum ordering must remain stable for any action arrays indexed by `NUM_PROBES_T32_ACTIONS` or `NUM_PROBES_T16_ACTIONS`.
- The IT-state macros encode CPSR bit knowledge inline; if architectural assumptions change, callers may silently make the wrong conditional-decoding choice.
- Exposing both top-level tables and decode functions increases the external surface area that must stay consistent.

## Test/build signals
- Build signal is successful compilation of Thumb probe support and correct sizing of any action arrays keyed by these enums.
- Interface tests should validate:
  - IT-state macro behavior on representative CPSR values
  - linkage for both decode functions
  - visibility of both top-level tables for probe tests
