# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/trait/assoc/get_set_loads_trait.hpp

## Purpose
Provides a compile-time trait for whether an associative container supports plural load accessors through its resize-policy trigger policy.

## Important APIs/Data Structures
- Primary template `regression_test_get_set_loacontainer_traits<Cntnr, Tag>` sets `value = false`.
- `regression_test_hash_get_set_loacontainer_traits<Cntnr>` reads `Cntnr::resize_policy::trigger_policy::get_set_loads`.
- `cc_hash_tag` and `gp_hash_tag` specializations inherit the hash-specific trait.

## Control Flow
- No runtime logic; capability is determined entirely by template specialization.
- The trait is selected by container category.

## Dependencies
- `ext/pb_ds/assoc_container.hpp`.

## Integration Points
- Used by `assoc/trait.hpp` to expose `get_set_loads` support to the random-regression harness.
- Intended to gate tests that query or update multiple load thresholds on hash containers.

## Risks
- The type names contain a persistent typo (`loacontainer`), so downstream code must match that spelling exactly.
- Like the single-load trait, it assumes specific nested policy members exist for hash categories.

## Test/Build Signals
- Compile-time only.
- Any API drift in PBDS resize-policy internals would break downstream template instantiation rather than this file directly.
