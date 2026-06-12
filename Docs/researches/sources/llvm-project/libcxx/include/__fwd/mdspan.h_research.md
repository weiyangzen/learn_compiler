# Research: sources/llvm-project/libcxx/include/__fwd/mdspan.h

## Purpose
This lightweight forward-declaration header forward-declares C++23 mdspan layout policies so other libc++ headers can name the facility without including its full definition.

## Important APIs/Data Structures
Important declarations/data are `layout_left`, `layout_right`, and `layout_stride`, each with nested `mapping<Extents>`.

## Control Flow
There is no runtime control flow. The header is compile-time plumbing: include guards and standard-version/feature macros select which declarations are visible, then namespace macros place the declarations into the libc++ `std` namespace variant.

## Dependencies
Dependencies are intentionally small and limited to configuration plus the few forward declarations or size/trait types required by the signatures. Observed includes in this header: `__config`, `__undef_macros`. Feature/availability gates observed: C++23.

## Integration Points
Integration point: mdspan declarations and layout mapping references. Public headers include this file to reduce dependency weight and avoid definition cycles.

## Risks
Forward declarations must exactly match the eventual definitions, default template arguments, feature-test availability, aliases, and preferred-name annotations. A mismatch can cause ODR issues, overload-resolution changes, or broken ABI/debugger names.

## Test/Build Signals
Build signal is successful transitive inclusion in every supported standard mode. Tests should verify the declarations are visible only under the intended feature macros, aliases match the full headers, and including this header before the full public header does not change behavior.
