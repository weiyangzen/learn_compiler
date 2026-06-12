# Research: sources/linux/include/linux/gcd.h

## Purpose
This small header declares the kernel greatest-common-divisor helper and a static key describing efficient find-first-set availability. It provides a shared numeric helper for subsystems that need GCD computation without reimplementing it.

## Important APIs/Data Structures
`DECLARE_STATIC_KEY_TRUE(efficient_ffs_key)` exposes a jump-label static key. `unsigned long gcd(unsigned long a, unsigned long b) __attribute_const__` declares the pure GCD routine.

## Control Flow
Callers pass two unsigned long values to `gcd()` and receive their greatest common divisor. The implementation is outside the header. The static key allows implementation or users to optimize based on efficient bit-scan behavior.

## Dependencies
The header depends on compiler attributes and jump-label static key declarations.

## Integration Points
Kernel subsystems can include this header where ratios, periods, alignment, or rate calculations need common-factor reduction. The static key integrates with jump-label infrastructure.

## Risks
The header itself has little risk, but callers must handle zero inputs according to the implementation contract. Overuse in hot paths should consider the actual implementation cost on the target architecture.

## Test/Build Signals
Build should verify jump-label declarations are available. Runtime/unit signals are GCD results for zero, equal, co-prime, and large inputs, plus any architecture-specific optimization paths keyed by `efficient_ffs_key`.
