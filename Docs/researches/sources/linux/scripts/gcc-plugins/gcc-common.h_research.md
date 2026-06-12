# Research: sources/linux/scripts/gcc-plugins/gcc-common.h

## Purpose
`gcc-common.h` is the compatibility and convenience umbrella header for Linux GCC plugins. It centralizes GCC internal includes, compatibility aliases, tree/gimple/cgraph helpers, pass registration macros, and version-specific shims.

## Important APIs/data structures
- Includes many GCC internal headers required by plugin C/C++ code.
- `PASS_INFO(NAME, REF, ID, POS)` builds a `register_pass_info`.
- Helpers such as `build_const_char_string()`, `add_type_attr()`, `get_pass_for_id()`, and cgraph/varpool wrappers normalize GCC API use.
- `gimple_ptr`/`const_gimple_ptr` typedefs and `as_a_*` wrappers abstract GIMPLE pointer types.
- Version guards handle `BUILDING_GCC_VERSION` differences.

## Control flow
The header executes no runtime logic beyond inline helper calls. The most substantive helper, `add_type_attr()`, updates canonical/main/variant type attributes consistently.

## Dependencies
It depends heavily on GCC plugin internal headers and `BUILDING_GCC_VERSION`, plus Linux-provided `compiler-version.h` from plugin compile flags.

## Integration points
All plugin implementation files in this subset include it. The pass-generator headers and plugin C files assume its compatibility macros and GCC namespace/types are available.

## Risks
GCC internal APIs are unstable; this header absorbs some churn but can lag newer versions. Attribute propagation through type variants is delicate and can affect compiler type identity.

## Test/build signals
Signals include all plugin sources compiling across supported GCC versions, no unresolved GCC internal symbols, and successful plugin pass registration at runtime.
