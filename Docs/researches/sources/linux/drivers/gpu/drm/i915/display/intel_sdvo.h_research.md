# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sdvo.h

## Purpose

`intel_sdvo.h` is the public display-driver header for SDVO support. It exposes the minimal SDVO interface needed by the rest of i915: probing/initializing an SDVO encoder and querying whether an SDVO port register is enabled.

## Important APIs/data structures

- `intel_sdvo_port_enabled(struct intel_display *display, i915_reg_t sdvo_reg, enum pipe *pipe)` reads SDVO port state and reports both enable status and selected pipe.
- `intel_sdvo_init(struct intel_display *display, i915_reg_t reg, enum port port)` probes and registers an SDVO encoder on a specific SDVO register/port pair.
- The header forward-declares `enum pipe`, `enum port`, and `struct intel_display` to avoid pulling in the full display type graph.
- `i915_reg_t` is imported from `i915_reg_defs.h` because the API takes an MMIO register token.

## Control flow

When `I915` is defined, the header declares the real functions implemented in `intel_sdvo.c`. Otherwise it provides static inline stubs returning `false`, allowing code that references SDVO hooks to compile out cleanly in non-i915 builds or configurations where SDVO support is unavailable.

## Dependencies

The header depends only on Linux basic types and the i915 register type definition. It deliberately avoids including connector, encoder, or DRM headers.

## Integration points

This file is included by i915 display initialization and state readout code that needs to conditionally initialize SDVO ports or check legacy SDVO register state. Its compile-time `I915` guard is an integration boundary between full driver builds and stubbed builds.

## Risks

- Callers must pass a valid `pipe` pointer to `intel_sdvo_port_enabled()` because the real implementation writes pipe selection even when the port is disabled.
- Stub behavior always returns `false`, so any build accidentally missing `I915` will silently lose SDVO probing.
- The API exposes raw register/port values; misuse with a non-SDVO register or invalid port is guarded in implementation, not in the header type system.

## Test/build signals

Build signals are straightforward: both `I915` and non-`I915` configurations should compile, and callers should not require full SDVO type definitions from this header. Runtime behavior is validated through successful SDVO probe paths and through hardware state readout that calls `intel_sdvo_port_enabled()`.
