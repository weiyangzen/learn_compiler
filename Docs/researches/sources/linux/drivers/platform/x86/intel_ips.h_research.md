# Research: sources/linux/drivers/platform/x86/intel_ips.h

## Purpose
This header declares the single cross-driver hook used by i915 to notify the Intel IPS driver that the graphics driver is available.

## Important APIs/data structures
The only API is `void ips_link_to_i915_driver(void);`.

## Control flow
No control flow is implemented here. The declaration allows another compilation unit to call into `intel_ips.c`, where the symbol is exported.

## Dependencies
The header has no includes and only carries SPDX and copyright comments.

## Integration points
It is included by code that needs to call `ips_link_to_i915_driver()` after i915 is ready, and by the IPS implementation that defines the function.

## Risks
The interface is intentionally narrow. Any change to the link semantics must be coordinated with both IPS and its i915 caller because no structure or versioning is present.

## Test/build signals
Build validation is the absence of missing-prototype or unresolved-symbol errors for `ips_link_to_i915_driver()`.
