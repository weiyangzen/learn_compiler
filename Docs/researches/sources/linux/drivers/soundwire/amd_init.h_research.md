# Research: sources/linux/drivers/soundwire/amd_init.h

## Purpose
This header shares the AMD SoundWire init-to-manager contract. It declares the manager startup function used by `amd_init.c` and provides a small MMIO read-modify-write helper.

## Important APIs and Data Structures
- `amd_sdw_manager_start(struct amd_sdw_manager *amd_manager)` is implemented in `amd_manager.c` and called after child platform devices are registered.
- `amd_updatel(void __iomem *mmio, int offset, u32 mask, u32 val)` reads a register, applies a mask, and writes the updated value.
- The header imports AMD SoundWire public types from `<linux/soundwire/sdw_amd.h>`.

## Control Flow
There is no standalone runtime flow in this header. Inline users call `amd_updatel()` for shared ACP or manager register updates, while `amd_init.c` calls the declared startup hook once manager probe has installed driver data.

## Dependencies
The helper depends on `readl()` and `writel()` being available through included kernel headers in consuming C files. The types depend on the public AMD SoundWire header.

## Integration Points
This header connects the AMD child manager module and the AMD initialization library. It avoids exposing the full manager-private header to `amd_init.c` while still allowing startup and register update sharing.

## Risks
- `amd_updatel()` is not locked; callers must hold any required shared ACP lock before updating shared registers.
- The helper writes `val` directly into the masked field rather than shifting a raw field value; callers must pass pre-positioned bit values.
- The declaration of `amd_sdw_manager_start()` creates a tight ordering assumption: platform child probe must finish before `sdw_amd_startup()` retrieves driver data.

## Test and Build Signals
- Header build coverage comes from `amd_init.c` and `amd_manager.c`.
- Sparse or CFI-style checks should validate the `void __iomem *` pointer arithmetic usage at call sites.
- Register tests should verify masked updates preserve unrelated bits.
