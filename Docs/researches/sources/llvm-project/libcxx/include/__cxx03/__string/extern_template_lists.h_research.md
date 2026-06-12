# Research: sources/llvm-project/libcxx/include/__cxx03/__string/extern_template_lists.h

## Purpose
Defines macro lists used to declare or instantiate libc++ string-related extern templates consistently across translation units.

## Important APIs/Data Structures
The header contains preprocessor list macros for common `basic_string`, stream, locale, and related template instantiation combinations. It does not define ordinary functions or classes.

## Control Flow
There is no runtime control flow. Including code expands these macros in contexts that provide a macro body for each listed type combination, allowing centralized maintenance of explicit instantiation declarations/definitions.

## Dependencies
Includes only `__config`; the actual listed template names are consumed by other headers or source files that include the necessary declarations.

## Integration Points
Used by libc++ ABI/build machinery to reduce duplicate template instantiations and to keep exported instantiation sets synchronized. It is tightly coupled to library configuration macros and supported character types.

## Risks
Changing list contents affects ABI, build size, and linker behavior. Missing an instantiation can increase code bloat or cause unresolved symbols; adding one can expose or require ABI that was not previously emitted.

## Test/Build Signals
Build and link tests are the primary signal, especially shared-library builds and configurations with/without wide or Unicode character support. ABI list checks should verify macro expansions remain intentional.
