# Research: sources/linux/arch/powerpc/platforms/pseries/rng.c

## Purpose
This file hooks the pseries hypervisor random source into the generic powerpc random-seed callback when firmware advertises an `ibm,random` device-tree node.

## Important APIs/Data Structures
- `pseries_get_random_long()`: wraps the `H_RANDOM` hypercall and returns one machine word of entropy on success.
- `pseries_rng_init()`: OF probe that assigns `ppc_md.get_random_seed`.

## Control Flow
During pseries setup, `pseries_rng_init()` looks for an `ibm,random` compatible OF node. If present, it installs `pseries_get_random_long` into the machine descriptor and drops the OF reference. Later randomness consumers call that machine hook, which issues `plpar_hcall(H_RANDOM)` and returns success/failure as a boolean-like integer.

## Dependencies
It depends on OF discovery, the pseries machine descriptor, and the `H_RANDOM` hypercall wrapper.

## Integration Points
The integration point is `ppc_md.get_random_seed`, which feeds the broader arch random infrastructure. The file is wired into the platform through `setup.c:pSeries_setup_arch()`.

## Risks
The implementation is deliberately minimal and exposes only a single-word seed interface. If firmware advertises the node but the hypercall repeatedly fails, callers simply get no random word and there is no local fallback or logging.

## Test/Build Signals
There is no standalone initcall; the signal is successful invocation from pseries setup and non-null `ppc_md.get_random_seed` on eligible systems. Validation is architecture-level entropy use on firmware exposing `ibm,random`.
