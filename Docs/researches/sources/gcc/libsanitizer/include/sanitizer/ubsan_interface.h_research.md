# Research: sources/gcc/libsanitizer/include/sanitizer/ubsan_interface.h

## Purpose
This header is the minimal public interface for UBSan runtime defaults. It lets applications provide a startup options string without exposing the internal undefined-behavior handlers themselves.

## Important APIs/data structures
- `__ubsan_default_options()` is the only exported function. It returns a user-defined string of runtime options.
- There are no structs, enums, or helper classes here.

## Control flow
There is no implementation logic. The expected flow is runtime startup calling `__ubsan_default_options()` before or during flag parsing, then merging that string with environment-driven configuration.

## Dependencies
The file depends on `sanitizer/common_interface_defs.h` for exported C ABI macros. Its semantics depend on UBSan’s internal flag parser, even though that implementation is outside the listed subset.

## Integration points
The only integration point is configuration injection from user code into the UBSan runtime. This makes the file intentionally low-risk and easy to keep ABI-stable.

## Risks
All policy is string-based, so malformed options are deferred to runtime parsing. Because this is the only symbol in the file, compatibility pressure is concentrated on keeping its name and calling convention stable.

## Test/build signals
The file is a classic public header: include guard, `extern "C"`, and one exported declaration. No explicit tests appear in the listed subset, so test/build signal is limited to its narrow and stable ABI shape.
