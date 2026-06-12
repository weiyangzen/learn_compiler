# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_type_traits.h

## Purpose
Implements a small self-contained subset of C++ type traits and forwarding utilities so sanitizer runtimes avoid depending on system C++ headers.

## Important APIs/Data Structures
- Trait bases: `true_type`, `false_type`, `integral_constant`.
- Type comparison and selection: `is_same`, `conditional`.
- Reference manipulation: `remove_reference`, `move`, `forward`.
- Compiler builtin-backed traits: `is_trivially_destructible`, `is_trivially_copyable`.

## Control Flow
This is compile-time infrastructure. Template specialization selects the correct type or boolean value, and `move`/`forward` are thin casts used by runtime containers and helpers. Feature detection flows through `__has_builtin` branches to prefer compiler intrinsics and otherwise fall back to conservative `false` traits.

## Dependencies
Depends on sanitizer internal definitions for attributes like `WARN_UNUSED_RESULT` and for basic type availability.

## Integration Points
Used widely by sanitizer runtime code that needs minimal STL-like behavior, perfect forwarding, or trait checks while staying independent from libc++/libstdc++ headers.

## Risks
The fallback trait implementations intentionally sacrifice precision for portability, so code relying on triviality detection may take slower or more conservative paths on compilers without the builtins. Any divergence from standard trait semantics can surface as subtle template-selection bugs.

## Test/Build Signals
Template compilation across sanitizer containers and helper classes is the main build signal. There are no runtime tests in this file itself, so regressions usually appear as compile failures or behavioral differences in components that use forwarding and triviality traits.
