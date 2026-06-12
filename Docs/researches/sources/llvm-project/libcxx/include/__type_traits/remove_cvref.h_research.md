# Research: sources/llvm-project/libcxx/include/__type_traits/remove_cvref.h

## Purpose
Implements C++20 `std::remove_cvref` and libc++ internal cvref stripping.

## Important APIs/Data Structures
`__remove_cvref_t<T>`, public `remove_cvref<T>`, and `remove_cvref_t<T>` remove references and then top-level cv. GCC-specific wrapping handles builtin behavior.

## Control Flow
The transform delegates to `__remove_cvref` where possible. The wrapper structure exists so aliases remain portable across compiler quirks.

## Dependencies
Only includes `__config` because the selected implementation is compiler-builtin based.

## Integration Points
Used by C++20 concepts, ranges, forwarding helpers, and tag-detection code that needs canonical object types.

## Risks
Compiler builtin availability and GCC differences are the main hazards. As with all cvref traits, pointer pointee cv is unaffected.

## Test/Build Signals
Static assertions should cover cvref combinations, arrays, functions, pointers, and public C++20 alias availability.
