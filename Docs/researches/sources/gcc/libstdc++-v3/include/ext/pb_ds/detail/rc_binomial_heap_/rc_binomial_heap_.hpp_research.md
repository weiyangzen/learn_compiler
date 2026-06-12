# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/rc_binomial_heap_/rc_binomial_heap_.hpp

## Purpose
Declares the redundant-counter binomial heap class, its public heap API, and the private helpers shared by implementation headers.

## Important APIs/Data Structures
Declared classes/structs:
- `rc_binomial_heap`
Primary functions/methods:
- `rc_binomial_heap`
- `~rc_binomial_heap`
- `swap`
- `push`
- `modify`
- `pop`
- `erase`
- `clear`
- `erase_if`
- `split`
Representative type aliases:
- `typedef binomial_heap_base<Value_Type, Cmp_Fn, _Alloc>`
- `typedef typename base_type::node_pointer 		node_pointer`
- `typedef typename base_type::node_const_pointer 	node_const_pointer`
- `typedef PB_DS_RC_C_DEC 				rc_t`
- `typedef Value_Type 				value_type`
- `typedef typename _Alloc::size_type 		size_type`
- `typedef typename _Alloc::difference_type 		difference_type`
- `typedef typename base_type::pointer 		pointer`

## Control Flow
- Key entry points in this file are `rc_binomial_heap, ~rc_binomial_heap, swap, push, modify, pop`.
- The implementation is header-only, so callers instantiate these templates inline and control flow is composed directly into the owning container's mutation or query path.
- Most state changes are guarded by debug assertions or trace macros rather than separate runtime validation layers.

## Dependencies
- `ext/pb_ds/detail/cond_dealtor.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/type_utils.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/binomial_heap_base_/binomial_heap_base_.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/rc_binomial_heap_/rc.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `debug/debug.h` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/rc_binomial_heap_/constructors_destructor_fn_imps.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/rc_binomial_heap_/debug_fn_imps.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/rc_binomial_heap_/erase_fn_imps.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with `binomial_heap_base_` for core node allocation and heap semantics, while the redundant counter adds a lazier consolidation layer. Public `priority_queue` instantiations reach these templates through pb_ds heap dispatch code rather than calling them directly.

## Risks
- Heap variants rely on nontrivial structural invariants across siblings, ranks, and root exposure; subtle bugs may only surface after long mutation sequences.

## Test/Build Signals
- Contains `_GLIBCXX_DEBUG` paths, so debug builds exercise extra invariant checks and are the clearest signal for structural regressions.
- Has optional `PB_DS_*TRACE_*` hooks that can emit internal state during targeted debugging runs.
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
- The presence of `assert_valid` indicates the maintainers expect post-mutation invariant checks to be meaningful when assertions are enabled.
