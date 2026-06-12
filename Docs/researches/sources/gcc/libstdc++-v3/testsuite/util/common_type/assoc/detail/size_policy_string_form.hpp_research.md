# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/detail/size_policy_string_form.hpp

## Purpose
This header provides name and XML mappings for PBDS hash-table size policies.

## Important APIs/Data Structures
- Forward declaration `size_policy_string_form<Size_Policy>`.
- Specialization for `hash_exponential_size_policy_t_<_Alloc>` returns `"exp_"`.
- Specialization for `hash_prime_size_policy_t_` returns `"prime_"`.
- `desc()` emits XML tags describing the underlying PBDS size policy type.

## Control Flow
- Pure template specialization with trivial static functions.

## Dependencies
- Includes `<string>`, the local template-policy header, and `<io/xml.hpp>`.

## Integration Points
- Used by `resize_policy_string_form` and, through it, by hash-container string descriptors.

## Risks
- Only the exponential and prime wrappers are supported.
- Naming is intentionally terse; accidental reuse for unrelated policies would reduce clarity.

## Test/Build Signals
- No direct tests.
- Downstream formatting failures are the main signal.
