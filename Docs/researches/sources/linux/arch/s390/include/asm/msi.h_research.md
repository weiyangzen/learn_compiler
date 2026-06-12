# Research: sources/linux/arch/s390/include/asm/msi.h

## Purpose
Overrides the generic isolated-MSI capability check for s390 despite the architecture not using `irq_domain` in the usual way.

## Important APIs/data structures
The only substantive API is `arch_is_isolated_msi()`, which returns `true`.

## Control flow
There is no branching. Generic MSI logic asks whether the architecture can provide isolated MSI behavior and s390 answers yes through this compatibility hook.

## Dependencies
Depends on `asm-generic/msi.h`. The detailed rationale is captured in the comment rather than in code.

## Integration points
Used by generic MSI management and by VFIO/interrupt-isolation logic that needs to know whether userspace-triggered MSIs are sufficiently isolated.

## Risks
The comment explicitly states this is less isolated than some other architectures because userspace can still trigger MSIs for kernel devices within the same GISA. Consumers must understand that the boolean is a compatibility statement, not a perfect security guarantee.

## Test/build signals
Signals come from working MSI-capable PCI device assignment and interrupt delivery. The subtle security/isolation tradeoff would be validated more by design review than by ordinary tests.
