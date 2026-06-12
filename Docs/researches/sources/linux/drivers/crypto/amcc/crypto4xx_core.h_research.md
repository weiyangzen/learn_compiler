# Research: sources/linux/drivers/crypto/amcc/crypto4xx_core.h

## Purpose
Defines the shared device, context, and algorithm structures for the PPC4xx crypto driver and declares the exported helpers implemented across `crypto4xx_core.c` and `crypto4xx_alg.c`.

## Important APIs/Data Structures
- `struct crypto4xx_device` and `struct crypto4xx_core_device`: represent the MMIO block, descriptor rings, algorithm list, IRQ/tasklet state, and optional TRNG.
- `struct pd_uinfo`: per-packet shadow state tying descriptor-ring entries back to async requests, SA/state records, and scatter/gather ownership.
- `struct crypto4xx_ctx`: per-transform hardware SA storage plus fallback cipher/aead handles.
- `struct crypto4xx_alg_common` and `struct crypto4xx_alg`: registration wrappers used by the core algorithm array and dynamic list.
- Inline endian-copy helpers `crypto4xx_memcpy_{to,from}_le32()` used heavily when filling SAs and IVs.

## Control Flow
The header does not run code, but it establishes the memory ownership model: requests map to `pd_uinfo` entries, transforms map to `crypto4xx_ctx`, and driver registration wraps algorithms in `crypto4xx_alg`. The exported prototypes define the split between SA allocation/setup in `crypto4xx_alg.c` and descriptor-ring submission in `crypto4xx_core.c`.

## Dependencies
Includes Crypto API internal headers for skcipher/aead/rng plus the PPC4xx register and SA layout headers. Nearly every AMCC driver file in this work item includes it.

## Integration Points
- Used by `crypto4xx_alg.c`, `crypto4xx_core.c`, and `crypto4xx_trng.c`.
- Bridges Kconfig-dependent TRNG support through the `struct crypto4xx_core_device` `trng` member.
- Its helper prototypes are the stable intra-driver API surface.

## Risks
This header is structurally critical: ring sizes, buffer sizes, and state flags such as `PD_ENTRY_BUSY` drive allocation and completion semantics. The `BUILD_PD_ACCESS` attribute decoration is compiler-version sensitive and could drift if prototypes change. Fallback transform storage is a union, so incorrect algorithm-type handling can alias the wrong software object.

## Test/Build Signals
Compilation of all AMCC objects against this header is the first signal. Runtime validation depends on the ring sizing and context layout here matching what `crypto4xx_core.c` allocates and what `crypto4xx_alg.c` expects when building SAs and request contexts.
