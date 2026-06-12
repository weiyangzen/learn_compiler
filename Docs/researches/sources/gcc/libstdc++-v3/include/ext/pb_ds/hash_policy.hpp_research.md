# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/hash_policy.hpp

## Purpose
Publishes the reusable hash probing, range hashing, trigger, size, and standard resize policy classes used by `pb_ds` hash tables.

## Important APIs/Data Structures
Declared classes/structs:
- `linear_probe_fn`
- `quadratic_probe_fn`
- `direct_mask_range_hashing`
- `direct_mod_range_hashing`
- `hash_load_check_resize_trigger`
- `cc_hash_max_collision_check_resize_trigger`
Primary functions/methods:
- `swap`
- `operator`
- `notify_resized`
- `hash_load_check_resize_trigger`
- `~hash_load_check_resize_trigger`
- `get_loads`
- `set_loads`
- `notify_insert_search_start`
- `notify_insert_search_collision`
- `notify_insert_search_end`
Representative type aliases:
- `typedef Size_Type size_type`
- `typedef Size_Type size_type`
- `typedef detail::mask_based_range_hashing<Size_Type> mask_based_base`
- `typedef Size_Type size_type`
- `typedef Size_Type size_type`
- `typedef detail::mod_based_range_hashing<size_type> mod_based_base`
- `typedef Size_Type size_type`
- `typedef PB_DS_SIZE_BASE_C_DEC size_base`
Key enums/constants:
- `/// Specifies whether the load factor can be accessed 	/// externally. The two options have different trade-offs in 	/// terms of flexibility, genericity, and encapsulation. 	external_load_access = External_Load_Access`
- `/// Specifies whether the load factor can be accessed 	/// externally. The two options have different trade-offs in 	/// terms of flexibility, genericity, and encapsulation. 	external_load_access = External_Load_Access`
- `external_size_access = External_Size_Access`

## Control Flow
- Key entry points in this file are `swap, operator, notify_resized, hash_load_check_resize_trigger, ~hash_load_check_resize_trigger, get_loads`.
- The implementation is header-only, so callers instantiate these templates inline and control flow is composed directly into the owning container's mutation or query path.
- Most state changes are guarded by debug assertions or trace macros rather than separate runtime validation layers.

## Dependencies
- `bits/c++config.h` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `algorithm` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `vector` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `cmath` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/exception.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/type_utils.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/hash_fn/mask_based_range_hashing.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/hash_fn/mod_based_range_hashing.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.

## Integration Points
This is a public policy surface. User code can name these classes directly in `cc_hash_table` and `gp_hash_table` template arguments, and the detail implementations included here supply the corresponding behavior.

## Risks
- Because these are public policy or API headers, signature changes would ripple into user code and not just internal detail instantiations.

## Test/Build Signals
- Contains `_GLIBCXX_DEBUG` paths, so debug builds exercise extra invariant checks and are the clearest signal for structural regressions.
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
- The presence of `assert_valid` indicates the maintainers expect post-mutation invariant checks to be meaningful when assertions are enabled.
