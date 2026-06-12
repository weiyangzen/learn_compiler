# Research: sources/gcc/libstdc++-v3/include/pstl/execution_defs.h

## Purpose

`execution_defs.h` defines the PSTL execution-policy types and the basic type-trait machinery used to recognize them. It is the smallest foundational header in this subset: it gives the rest of the PSTL code a stable vocabulary for `seq`, `par`, `par_unseq`, and `unseq`, plus an internal SFINAE gate for public overload declarations.

## Important APIs/Data Structures

- Execution policy classes in `__pstl::execution::v1`:
  - `sequenced_policy`
  - `parallel_policy`
  - `parallel_unsequenced_policy`
  - `unsequenced_policy`
- Inline constexpr policy objects:
  - `seq`
  - `par`
  - `par_unseq`
  - `unseq`
- `is_execution_policy<_Tp>` marks the four policy classes as true and defaults every other type to `false_type`.
- `is_execution_policy_v` is provided when `_PSTL_CPP14_VARIABLE_TEMPLATES_PRESENT` is available.
- `__pstl::__internal::__enable_if_execution_policy<_ExecPolicy, _Tp>` is the internal SFINAE alias used to constrain overloads so they participate only when the first argument is an execution policy.
- Forward declarations for `__serial_tag<_IsVector>` and `__parallel_tag<_IsVector>` establish the internal tag types later completed in `execution_impl.h`.

## Control Flow

- There is almost no runtime control flow here. The header works almost entirely at compile time through type definitions, specializations, and aliases.
- Public PSTL overload declarations and definitions use `__enable_if_execution_policy` to reject non-policy calls during overload resolution.
- The trait checks remove cv/ref qualifiers differently depending on `_GLIBCXX_RELEASE`:
  - GCC 9 and newer use `std::__remove_cvref_t<_ExecPolicy>`.
  - Older configurations fall back to `std::decay<_ExecPolicy>::type`.
- Higher layers later map these types to backend tags, but this header is strictly the policy-definition and recognition layer.

## Dependencies

- Includes `<type_traits>` only.
- Depends on libstdc++ configuration macros such as `_GLIBCXX17_INLINE`, `_PSTL_CPP14_VARIABLE_TEMPLATES_PRESENT`, and `_GLIBCXX_RELEASE`.
- Is consumed by `execution_impl.h` and `glue_algorithm_defs.h`.

## Integration Points

- Public PSTL algorithm overload declarations in `glue_algorithm_defs.h` use `__enable_if_execution_policy` from this header as their primary participation constraint.
- `execution_impl.h` builds on the forward-declared `__serial_tag` and `__parallel_tag` types to associate policy classes with iterator-category-aware backend tags.
- The policy objects (`seq`, `par`, `par_unseq`, `unseq`) are the user-facing handles that eventually drive the internal brick/pattern/backend dispatch in `algorithm_impl.h`.

## Risks

- The trait list is closed and explicit. Any future policy type must be added here or the rest of the PSTL overload set will ignore it.
- The SFINAE alias depends on libstdc++ internal traits or release checks, so compatibility across compiler versions is maintained by preprocessor branching rather than a single uniform implementation.
- Forward declarations of internal tags mean this header cannot independently describe execution behavior; consumers must include the implementation layer to turn policy types into actionable dispatch metadata.

## Test/Build Signals

- This file should compile in very low-level contexts because its dependency surface is minimal.
- The main correctness signal is overload participation: if PSTL algorithm declarations stop accepting `seq`, `par`, `par_unseq`, or `unseq`, this header is one of the first places to inspect.
- Version-conditional use of `std::__remove_cvref_t` versus `std::decay` signals active compatibility maintenance across multiple libstdc++ release lines.
