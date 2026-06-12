# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/list_update_policy.hpp

## Purpose
Publishes list-update policies used by list-based associative containers, including move-to-front and counter-based strategies.

## Important APIs/Data Structures
Declared classes/structs:
- `lu_move_to_front_policy`
- `lu_counter_policy`
Primary functions/methods:
- `operator`
Representative type aliases:
- `typedef _Alloc 					allocator_type`
- `typedef null_type 					metadata_type`
- `typedef typename detail::rebind_traits<_Alloc, metadata_type>::reference`
- `typedef _Alloc 					allocator_type`
- `typedef typename allocator_type::size_type       	size_type`
- `typedef detail::lu_counter_metadata<size_type> 	metadata_type`
- `typedef detail::lu_counter_policy_base<size_type> 	base_type`
- `typedef typename detail::rebind_traits<_Alloc, metadata_type>::reference`
Key enums/constants:
- `/// When some element is accessed this number of times, it 	  /// will be moved to the front of the list. 	  max_count = Max_Count`

## Control Flow
- Key entry points in this file are `operator`.
- The implementation is header-only, so callers instantiate these templates inline and control flow is composed directly into the owning container's mutation or query path.
- Most state changes are guarded by debug assertions or trace macros rather than separate runtime validation layers.

## Dependencies
- `bits/c++config.h` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `cstdlib` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/types_traits.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/list_update_policy/lu_counter_metadata.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/tag_and_trait.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.

## Integration Points
This is a public policy surface for list-update containers. `lu_map_` instantiations call these policies whenever elements are accessed to decide whether metadata changes imply node promotion.

## Risks
- Because these are public policy or API headers, signature changes would ripple into user code and not just internal detail instantiations.

## Test/Build Signals
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
