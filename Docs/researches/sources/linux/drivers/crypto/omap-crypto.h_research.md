# Research: sources/linux/drivers/crypto/omap-crypto.h

## Purpose
Defines the public flag vocabulary and function prototypes for the shared OMAP crypto scatterlist-alignment helper library implemented in `omap-crypto.c`.

## Important APIs/Data Structures
- Error/decision enum values:
  - `OMAP_CRYPTO_NOT_ALIGNED`
  - `OMAP_CRYPTO_BAD_DATA_LENGTH`
- State bits recorded into driver flag fields:
  - `OMAP_CRYPTO_DATA_COPIED`
  - `OMAP_CRYPTO_SG_COPIED`
  - `OMAP_CRYPTO_COPY_MASK`
- Policy bits controlling alignment handling:
  - `OMAP_CRYPTO_COPY_DATA`
  - `OMAP_CRYPTO_FORCE_COPY`
  - `OMAP_CRYPTO_ZERO_BUF`
  - `OMAP_CRYPTO_FORCE_SINGLE_ENTRY`
- Prototypes:
  - `omap_crypto_align_sg()`
  - `omap_crypto_cleanup()`

## Control Flow
- Driver code includes this header, chooses policy bits per request direction, and stores returned copy-state bits in per-device flags.
- The same `flags_shift` domain is later fed to `omap_crypto_cleanup()` to release or copy back temporary state consistently.

## Dependencies
- Relies on Linux bit macros (`BIT`) and scatterlist types via transitive inclusion from users.
- Paired directly with `omap-crypto.c`; no independent logic lives here.

## Integration Points
- Used by OMAP DES and likely AES request preparation paths.
- Serves as the narrow reusable interface between common SG alignment code and per-algorithm hardware drivers.

## Risks
- Small API surface, but callers must preserve consistent `flags_shift` values or cleanup semantics break.
- Force-copy and force-single-entry policies are subtle; misuse can add unnecessary bounce buffering or aliasing hazards.

## Test/Build Signals
- Compile success depends on consumers matching the declared function signatures.
- Runtime signal is that callers can interpret return codes and flag bits consistently across prepare/cleanup stages.
