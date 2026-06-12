# Research: sources/linux/drivers/crypto/atmel-aes-regs.h

## Purpose
Provides the register offsets and bitfield definitions for the Atmel AES hardware block, covering core cipher control, GCM/XTS extensions, padding/PLIP controls, interrupt bits, and register array helpers.

## Important APIs/Data Structures
- Core register offsets: `AES_CR`, `AES_MR`, `AES_ISR`, `AES_IMR`, `AES_IDATAR(x)`, `AES_ODATAR(x)`, `AES_IVR(x)`, `AES_KEYWR(x)`.
- Mode bits for encrypt/decrypt, key size, operation mode (`ECB`, `CBC`, `CTR`, `GCM`, `XTS`), DMA source mode, dual buffering, and control-key fields.
- GCM and tag registers: `AES_AADLENR`, `AES_CLENR`, `AES_GHASHR(x)`, `AES_TAGR(x)`, `AES_CTRR`, `AES_GCMHR(x)`.
- Extended mode register bits `AES_EMR_*` used by authenc/SPLIP flows.
- Tweak and alpha registers `AES_TWR(x)` and `AES_ALPHAR(x)` for XTS.
- `AES_HW_VERSION` for capability probing.

## Control Flow
There is no executable logic in this header. Drivers consume these constants to program the AES hardware state machine: reset and start operations through `AES_CR`, configure modes through `AES_MR`, move keys/IV/data through the indexed register helpers, and monitor interrupts and capability versioning.

## Dependencies
- Included directly by `atmel-aes.c`.
- Relies only on standard preprocessor arithmetic and the `BIT()` macro supplied through transitive kernel headers.

## Integration Points
- Defines the hardware contract for the Atmel AES driver’s CPU, DMA, GCM, XTS, and authenc code paths.
- Version and mode bits here determine which code paths in `atmel-aes.c` are legal or available on a given SoC revision.

## Risks
- These macros are reused pervasively in the AES driver, so a wrong shift or mask can break all modes at once.
- Some fields such as `AES_MR_SMOD_*`, `AES_EMR_*`, and `AES_MR_OPMOD_*` are only meaningful on specific hardware revisions or subfeatures; misuse can silently misconfigure the engine.

## Test/Build Signals
- Compile-time validation comes from successful inclusion and use across the AES driver.
- Runtime validation is indirect: correct register programming should yield expected cipher/authentication behavior, while incorrect constants typically surface as interrupt anomalies or wrong cryptographic output.
