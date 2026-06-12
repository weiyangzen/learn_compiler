# Research: sources/linux/include/linux/static_call_types.h

## Purpose
This header defines the low-level names, structures, and call-site typing machinery shared by static-call implementations.

## Important APIs/Data Structures
Important macros include `STATIC_CALL_KEY()`, `STATIC_CALL_TRAMP()`, their string forms and prefix lengths, `STATIC_CALL_SITE_TAIL`, `STATIC_CALL_SITE_INIT`, `DECLARE_STATIC_CALL()`, `__raw_static_call()`, `__static_call()`, `static_call_mod()`, and `static_call()`. Important structures are `static_call_site` and `static_call_key`.

## Control Flow
There is no runtime implementation here. Preprocessor branches select whether `static_call()` resolves to a trampoline address, addressable inline-patching key, module-safe raw trampoline, or generic function pointer.

## Dependencies
It depends on basic types, stringification, compiler addressability helpers, and static-call configuration macros.

## Integration Points
`static_call.h`, architecture static-call code, modules, and objtool/compiler-plugin generated `.static_call_sites` entries rely on this type and naming contract.

## Risks
Risks include symbol-prefix mismatches breaking tooling, stripping key symbols needed by objtool, misinterpreting low-bit flags in `static_call_site::key`, and module code accidentally gaining update access when only trampoline access was intended.

## Test/Build Signals
Signals include static-call inline and non-inline builds, module builds using `static_call_mod()`, objtool static-call site generation, and symbol export checks for key/trampoline names.
