# Research: sources/linux/arch/arm/include/asm/archrandom.h

## Purpose
Provides the ARM32 architecture override for random-number capability probing, explicitly reporting no SMCCC TRNG support before falling back to generic helpers.

## Important APIs/data structures
- `smccc_probe_trng()`: `__init` inline hook returning `false`.
- Inclusion of `asm-generic/archrandom.h`.

## Control flow
There is only one ARM-specific decision: `smccc_probe_trng()` always returns false, so any generic archrandom logic will not treat ARM32 as having an SMCCC-discoverable TRNG through this path.

## Dependencies
Depends on the generic archrandom header for the remainder of the interface.

## Integration points
Hooks into generic random subsystem architecture probing. It is the ARM32 answer to “can firmware-advertised SMCCC TRNG be used here?”

## Risks
The hardcoded false means this header intentionally leaves functionality on the table if future ARM32 environments did grow such support; the generic layer would never discover it through this hook.

## Test/build signals
Build signal is straightforward inclusion. Runtime effect is that SMCCC TRNG probing is disabled on ARM32.
