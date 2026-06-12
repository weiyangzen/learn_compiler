# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/template_policy.hpp

## Purpose
This header wraps PBDS hash, resize, probe, and list-update policies in test-friendly template forms so they can participate in typelists and expose stable type identities.

## Important APIs/Data Structures
- Wrappers include `direct_mask_range_hashing_t_`, `direct_mod_range_hashing_t_`, `hash_load_check_resize_trigger_t_`, `cc_hash_max_collision_check_resize_trigger_t_`, `hash_prime_size_policy_t_`, `hash_exponential_size_policy_t_`, `linear_probe_fn_t_`, `quadratic_probe_fn_t_`, `lu_counter_policy_t_`, and `lu_move_to_front_policy_t_`.
- Trigger-policy wrappers encode non-type template parameters for min/max load thresholds and external-access behavior.
- Some wrappers expose `base_type` and enum flags like `get_set_loads` / `get_set_load`.

## Control Flow
- There is no runtime control flow except constructors that pass fixed threshold values to PBDS base classes.
- The main function of the file is to produce distinct policy types with template parameters baked into their identity.

## Dependencies
- Includes `<ext/typelist.h>`, `<ext/pb_ds/hash_policy.hpp>`, `<ext/pb_ds/tree_policy.hpp>`, and `<ext/pb_ds/list_update_policy.hpp>`.

## Integration Points
- This file underpins both `common_type.hpp` and the various `*_string_form.hpp` helpers.
- It provides the policy wrapper vocabulary used throughout PBDS tests.

## Risks
- Wrapper/base-class inheritance assumes PBDS policy constructors and template parameters remain stable.
- Because many downstream traits key on exact wrapper types, changing these wrappers can have broad fallout.

## Test/Build Signals
- No standalone runtime tests.
- Any PBDS type-family or formatter instantiation failure can originate from wrapper mismatches here.
