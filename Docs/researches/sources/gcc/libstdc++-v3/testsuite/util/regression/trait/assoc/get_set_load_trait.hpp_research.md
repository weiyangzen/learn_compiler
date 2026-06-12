# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/trait/assoc/get_set_load_trait.hpp

## Purpose
Defines a capability trait indicating whether an associative container exposes a single-load-factor getter/setter interface through its resize-policy trigger policy.

## Important APIs/Data Structures
- Primary template `regression_test_get_set_load_traits<Cntnr, Tag>` defaults `value` to `false`.
- `regression_test_hash_get_set_load_traits<Cntnr>` reads `Cntnr::resize_policy::trigger_policy::get_set_load`.
- Specializations for `cc_hash_tag` and `gp_hash_tag` inherit the hash-specific trait.

## Control Flow
- This is compile-time trait selection only.
- Container-category dispatch chooses either the default `false` or the hash-specific lookup.

## Dependencies
- `ext/pb_ds/assoc_container.hpp` for the PBDS container-category tags.

## Integration Points
- Consumed by the higher-level `regression_test_traits` wrapper in `assoc/trait.hpp`.
- Lets random-regression code decide whether `get_set_load()` tests are valid for a given container type.

## Risks
- The trait assumes the nested `resize_policy::trigger_policy` structure exists for hash containers; category mismatches would cause template errors.
- Only `cc_hash_tag` and `gp_hash_tag` are recognized, so other load-aware container types would need explicit specialization.

## Test/Build Signals
- Pure compile-time metadata with no runtime behavior.
- Failures surface as template instantiation errors in downstream regression harnesses if the nested policy API changes.
