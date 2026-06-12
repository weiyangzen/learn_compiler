# Research: sources/linux/drivers/net/wireless/broadcom/b43/sdio.h

## Purpose
`sdio.h` defines the b43 SDIO support boundary. It exposes real SDIO glue APIs when `CONFIG_B43_SDIO` is enabled and no-op or `-ENODEV` stubs when SDIO support is compiled out.

## Important APIs/Data Structures
- `struct b43_sdio` wraps an `struct ssb_bus` plus an opaque b43 IRQ target and function pointer.
- Enabled-build APIs: `b43_sdio_request_irq()`, `b43_sdio_free_irq()`, `b43_sdio_init()`, and `b43_sdio_exit()`.
- Disabled-build inline stubs return `-ENODEV` for IRQ request, do nothing for IRQ free and exit, and return success for init.

## Control Flow
The header uses `#ifdef CONFIG_B43_SDIO` to choose between real declarations and stubs. This lets common b43 code call SDIO initialization paths unconditionally while preserving a clean build when SDIO support is disabled.

## Dependencies
- Includes `<linux/ssb/ssb.h>` for `struct ssb_bus`.
- Forward declares `struct b43_wldev`.
- Real implementations live in `sdio.c`.

## Integration Points
- b43 module lifecycle code uses `b43_sdio_init()` and `b43_sdio_exit()` without needing local preprocessor checks.
- b43 interrupt setup uses `b43_sdio_request_irq()` and `b43_sdio_free_irq()` for SDIO-hosted devices.
- `struct b43_sdio` is stored as SDIO drvdata by `sdio.c`.

## Risks
- Callers must handle `-ENODEV` from the stubbed `b43_sdio_request_irq()` path.
- The stubbed `b43_sdio_init()` returns success when SDIO is disabled, so callers cannot infer SDIO availability from init success alone.
- The handler pointer in `struct b43_sdio` has no additional lifetime protection beyond the setup/free protocol.

## Test/Build Signals
- Build with `CONFIG_B43_SDIO=y/m` validates real declarations against `sdio.c`.
- Build without `CONFIG_B43_SDIO` validates that users compile against the inline stubs.
- Runtime IRQ behavior is only present in the enabled configuration.
