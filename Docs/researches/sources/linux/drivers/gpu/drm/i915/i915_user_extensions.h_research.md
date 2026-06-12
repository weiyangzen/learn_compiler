# Research: sources/linux/drivers/gpu/drm/i915/i915_user_extensions.h

## Purpose
`i915_user_extensions.h` declares the callback type and parser entry point for i915 UAPI extension chains.

## Important APIs/data structures
It forward-declares `struct i915_user_extension`, defines `i915_user_extension_fn` as a callback taking the user extension pointer plus caller data, and declares `i915_user_extensions()`.

## Control flow
The header contains no runtime logic. Callers provide a callback table indexed by extension name and pass their IOCTL-specific state through `data`.

## Dependencies
It intentionally uses a forward declaration and does not include the full UAPI header, keeping dependencies light for parser users.

## Integration points
Extensible i915 IOCTL implementations include this header to validate and dispatch chained extension records.

## Risks
Callbacks receive user pointers and must continue to use safe user-access helpers. The parser enforces generic reserved-field and dispatch rules but cannot validate extension-specific payloads.

## Test/build signals
Compilation checks callback signatures. Runtime validation comes from the parser implementation and IOCTL tests that exercise extension chains.
