# Research: sources/linux/drivers/crypto/ccree/cc_fips.h

## Purpose
This header declares the ccree FIPS integration API and the TEE/REE status-bit encodings, while providing stubbed no-op implementations when FIPS support is disabled.

## Important APIs/Data Structures
- `enum cc_fips_status`: bit values for module OK/error and REE/TEE status synchronization.
- Real API under `CONFIG_CRYPTO_FIPS`:
  - `cc_fips_init()`
  - `cc_fips_fini()`
  - `fips_handler()`
  - `cc_set_ree_fips_status()`
  - `cc_tee_handle_fips_error()`
- Stubbed inline versions under the non-FIPS build path.

## Control Flow
- `cc_driver.c` calls the FIPS hooks unconditionally; this header decides whether those names bind to the implementation in `cc_fips.c` or to zero-cost stubs.
- In non-FIPS builds, initialization always succeeds and runtime interrupt/error hooks do nothing.

## Dependencies
- Depends on `struct cc_drvdata` and boolean types supplied by the wider driver stack.
- Uses `S32_MAX` in the enum sentinel, relying on transitive inclusion from driver headers in normal use.

## Integration Points
- This header is the compile-time seam between the core driver and optional FIPS behavior.
- The status bits here are consumed both by the implementation in `cc_fips.c` and by the ISR logic in `cc_driver.c`.

## Risks
- Because non-FIPS stubs silently succeed, a misconfigured build could omit FIPS behavior without any probe-time warning.
- The bit encodings are hardware-facing and must remain aligned with the MMIO protocol used by `cc_fips.c`.

## Test/Build Signals
- Build signal: `CONFIG_CRYPTO_FIPS` selects between real logic and stubs.
- Runtime signal: only FIPS-enabled builds can react to `CC_GPR0_IRQ_MASK` through the FIPS subsystem.

