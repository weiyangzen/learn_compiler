# Research: sources/linux/arch/mips/include/asm/octeon/octeon-model.h

## Purpose
`octeon-model.h` is the model-identification layer for Octeon processors. It defines chip/family/revision constants and the matching logic behind `OCTEON_IS_MODEL()`.

## Important APIs/data structures
- Large constant set of `OCTEON_CN*` and `OCTEON_CNF*` model IDs, including pass-specific and family-wide forms.
- Matching flag bits such as `OM_IGNORE_REVISION`, `OM_CHECK_SUBMODEL`, `OM_IGNORE_MINOR_REVISION`, and family-match bits.
- Mask constants like `OCTEON_FAMILY_MASK`, `OCTEON_PRID_MASK`, `OCTEON_38XX_*`, and `OCTEON_58XX_*`.
- Core APIs/macros:
  - `__OCTEON_IS_MODEL_COMPILE__()` performs the full comparison logic.
  - `__octeon_is_model_runtime__()` feeds it with `cvmx_get_proc_id()`.
  - `OCTEON_IS_MODEL(x)` is the public predicate.
  - Family helpers `OCTEON_IS_OCTEON1/PLUS/2/3()`.
  - `cvmx_get_octeon_family()` extracts the family field.

## Control flow
- Runtime matching is one function call: read processor ID, then apply the macro-expanded compare logic.
- The comparison logic splits into pre-CN58XX and CN58XX-and-later revision encodings, then considers flags for revision-agnostic, minor-revision-agnostic, submodel, previous-model, or family-wide matching.
- `OCTEON_IS_COMMON_BINARY()` is fixed to `1` in this tree, so matching is always runtime-oriented.

## Dependencies
- Requires `cvmx_get_proc_id()` and `cvmx_read_csr()` declarations.
- Includes `octeon-feature.h` at the end so model and feature predicates are tightly coupled.

## Integration points
- This is the base dependency for nearly every Octeon family/feature decision in the subset.
- `octeon-feature.h`, `cvmx-spi.h`, `cvmx-sli-defs.h`, `cvmx-pow.h`, and many register-definition users depend on these model constants.

## Risks
- The matching macro is dense and easy to misuse outside the intended `OCTEON_IS_MODEL()` wrapper.
- Specific-model checks must precede family checks in caller logic, as the header’s own comments warn.
- New silicon revisions require table maintenance; otherwise features and register layouts can be misdetected.

## Test/build signals
- Build-time signal is successful macro expansion and inclusion across the Octeon stack.
- Real confidence comes from running on multiple chip families/revisions; no such validation was performed here.
