# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/detail/probe_fn_string_form.hpp

## Purpose
This helper renders PBDS probe-function policy types into short names and XML descriptors.

## Important APIs/Data Structures
- `probe_fn_string_form<linear_probe_fn_t_<...>>` returns `"linp_"`.
- `probe_fn_string_form<quadratic_probe_fn_t_<...>>` returns `"quadp_"`.
- `probe_fn_string_form<__gnu_pbds::null_type>` returns an empty short name and explicit null-type XML.

## Control Flow
- The template specialization selected by `Probe_Fn` determines the output strings.

## Dependencies
- Includes `<string>`, `<common_type/assoc/template_policy.hpp>`, and `<io/xml.hpp>`.

## Integration Points
- Used in `gp_hash_table` string rendering inside associative `ds_string_form`.
- Contributes to stable benchmark names and machine-readable XML metadata.

## Risks
- New probe strategies require explicit support here.
- Returning an empty name for `null_type` is intentional but can make concatenated names ambiguous if callers are not careful.

## Test/Build Signals
- No direct test body.
- Breakage appears in hash-container report labels or compile-time specialization failures.
