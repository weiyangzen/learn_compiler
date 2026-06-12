# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_type_traits.cpp

## Purpose
Provides out-of-line definitions for the static `value` members of `true_type` and `false_type` so sanitizer code can use local type-trait shims without depending on the system standard library.

## Important APIs/Data Structures
- `__sanitizer::true_type::value`
- `__sanitizer::false_type::value`

## Control Flow
There is no runtime flow beyond constant storage emission. The translation unit exists so references to these static members have a definition at link time.

## Dependencies
Depends only on `sanitizer_type_traits.h`.

## Integration Points
Linked into sanitizer runtime objects that instantiate or reference the lightweight trait types from the companion header.

## Risks
Low functional risk; the main failure mode is ODR/linkage breakage if these definitions are removed or duplicated while the header still declares them.

## Test/Build Signals
This file is effectively a link-support unit. Successful sanitizer builds that use the custom traits without unresolved symbols are the main signal.
