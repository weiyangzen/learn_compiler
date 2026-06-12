# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/detail/resize_policy_string_form.hpp

## Purpose
This header formats `hash_standard_resize_policy` instances by delegating to their component size and trigger policy formatters.

## Important APIs/Data Structures
- Primary forward declaration `resize_policy_string_form<Resize_Policy>`.
- Specialization for `__gnu_pbds::hash_standard_resize_policy<Size_Policy, Trigger_Policy, External_Size_Access, Size_Type>`.
- `name()` concatenates `size_policy_string_form<Size_Policy>::name()` with `trigger_policy_string_form<Trigger_Policy>::name()`.
- `desc()` emits nested XML for the composed resize policy.

## Control Flow
- Template specialization decomposes the resize policy into type parameters and forwards formatting to helper traits.

## Dependencies
- Includes the size-policy and trigger-policy formatter headers, `<common_type/assoc/template_policy.hpp>`, and `<io/xml.hpp>`.

## Integration Points
- Used by hash-table `ds_string_form` logic.
- Couples low-level PBDS resize-policy configuration to benchmark-report naming.

## Risks
- Assumes hash resize policies use the exact `hash_standard_resize_policy` template shape.
- Changes in helper output propagate to all hash container labels.

## Test/Build Signals
- No standalone execution.
- Problems surface as compile errors or malformed composite resize-policy descriptions.
