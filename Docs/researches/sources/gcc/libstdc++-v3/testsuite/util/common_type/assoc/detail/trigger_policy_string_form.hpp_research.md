# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/detail/trigger_policy_string_form.hpp

## Purpose
This header renders PBDS hash resize-trigger policies into stable short names and XML descriptors, including parameter values and external-access capability.

## Important APIs/Data Structures
- `trigger_policy_string_form<hash_load_check_resize_trigger_t_<...>>`.
- `trigger_policy_string_form<cc_hash_max_collision_check_resize_trigger_t_<...>>`.
- `name()` encodes `External_Access` and numeric ratios into compact identifiers.
- `desc()` emits XML with the external-access flag and load thresholds.

## Control Flow
- Template specialization on trigger policy type chooses the formatting strategy.
- Both specializations build strings from non-type template parameters via `std::ostringstream`.

## Dependencies
- Includes `<string>`, `<common_type/assoc/template_policy.hpp>`, and `<io/xml.hpp>`.

## Integration Points
- Used by `resize_policy_string_form` to describe composed hash resize policies.
- The encoded names distinguish regression containers with externally visible load parameters from performance containers without that access.

## Risks
- The very compact names are parameter-sensitive, so small policy changes ripple through generated report identifiers.
- Unsupported trigger types need explicit specializations.

## Test/Build Signals
- No direct tests.
- Failures appear in malformed policy names or compile-time specialization gaps.
