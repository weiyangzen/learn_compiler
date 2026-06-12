# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_policy_types.h

## Purpose

This header defines the small top-level DML2.1 policy parameter block. It captures tuning values that influence display mode optimization rather than direct hardware capability or per-mode display configuration.

## Important APIs/data structures

- `struct dml2_policy_parameters` contains:
  - `odm_combine_dispclk_threshold_khz`, a display clock threshold used to steer ODM combine policy.
  - `max_immediate_flip_latency`, a maximum immediate flip latency budget.

## Control flow

There is no executable control flow in this header. Its fields are intended to be loaded into a larger DML instance or policy/optimization flow and then consulted by PMO or mode support code. Within the listed files, `dml_top_types.h` includes this header so policy fields are part of the public top-level type surface, but the DCN4 core implementation in this subset does not directly dereference `dml2_policy_parameters`.

## Dependencies

This header has no includes and defines only primitive integer fields. It is pulled into the public umbrella header `dml_top_types.h` alongside display configuration, SoC parameters, and DCHUB register output types.

## Integration points

- `dml_top_types.h` is the direct integration point and makes this policy type available to top-level DML clients.
- Policy consumers outside this file set likely use `odm_combine_dispclk_threshold_khz` when selecting ODM behavior and `max_immediate_flip_latency` when evaluating immediate flip support.
- The DCN4 mode support and programming results include ODM and immediate flip information, so this policy block is conceptually upstream of those outputs even though the listed DCN4 file delegates those choices to calculation and optimization layers.

## Risks

- The structure has no versioning or validation; adding fields or changing units requires all producers and consumers to be updated consistently.
- The units are implied by field names, not enforced. Passing MHz or microseconds where kHz or an implementation-defined latency unit is expected can skew mode selection.
- Because this is a compact policy surface, downstream code may treat zero as a meaningful default; initialization policy must be explicit.

## Test/build signals

- Build signal: `dml_top_types.h` should include this header cleanly without needing external dependencies.
- Behavioral signal: ODM combine selection should change predictably when the display clock threshold is varied.
- Behavioral signal: immediate flip support decisions should respect `max_immediate_flip_latency` where the policy is consumed.
