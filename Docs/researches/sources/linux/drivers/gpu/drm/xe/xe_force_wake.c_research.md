# Research: sources/linux/drivers/gpu/drm/xe/xe_force_wake.c

## Purpose
`xe_force_wake.c` manages GT forcewake power domains. It initializes domain register mappings and provides refcounted wake/sleep operations so callers can safely access power-gated MMIO/register blocks.

## Important APIs/data structures
Public APIs are `xe_force_wake_init_gt()`, `xe_force_wake_init_engines()`, `xe_force_wake_get()`, `xe_force_wake_put()`, and `xe_force_wake_domain_to_str()`. It operates on `struct xe_force_wake` and `struct xe_force_wake_domain`.

## Control flow
GT init always initializes the GT domain, selecting the MTL ack register on graphics version 12.70+. Engine init adds render, VDBOX, VEBOX, and GSC domains based on GT type and engine mask. `xe_force_wake_get()` validates the requested single domain or all-domains token, increments domain refs under spinlock, writes wake requests for domains transitioning from zero refs, waits for acknowledgments, records awake domains, and returns an opaque bitmask of successfully acquired refs. `xe_force_wake_put()` converts all-domains refs to initialized domains, decrements refs, writes sleep requests for domains reaching zero, waits for sleep acknowledgments, and clears awake bits.

## Dependencies
The file depends on DRM utility helpers, GT forcewake register definitions, GT/MMIO helpers, and SR-IOV detection. VF mode skips actual MMIO control/wait operations.

## Integration points
MMIO readers, fdinfo timestamp reads, EU-stall sampling, and other GT register access paths take forcewake refs before touching gated domains. Scoped cleanup helpers are declared in the header.

## Risks
Callers must release exactly the returned ref mask; failed wake domains are removed from it. Ack timeouts leave warnings and can indicate unreliable MMIO when ack reads as `0xffffffff`. The API expects a single requested domain except for `XE_FORCEWAKE_ALL`.

## Test/build signals
Runtime signals include forcewake ack warnings, lockdep assertions through header helpers, correct awake-domain bits, and safe register access after scoped forcewake acquisition.
