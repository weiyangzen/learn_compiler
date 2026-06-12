# Research: sources/linux/drivers/gpu/ipu-v3/ipu-pre.c

## Purpose
This file implements the i.MX6QP IPU Prefetch Resolve Engine support used with DRM display paths. PRE reads linear or Vivante tiled buffers, resolves/prefetches scanlines into IRAM, and feeds PRG/IPU display channels with a stable buffer address.

## Important APIs/Data Structures
- `struct ipu_pre` stores list linkage, device, MMIO registers, AXI clock, IRAM pool, allocated IRAM buffer address/virtual pointer, and current stream state.
- Global `ipu_pre_list`, `ipu_pre_list_mutex`, and `available_pres` track probed PRE instances for PRG lookup/allocation.
- Public APIs include `ipu_pre_get_available_count()`, `ipu_pre_lookup_by_phandle()`, `ipu_pre_get()`, `ipu_pre_put()`, `ipu_pre_configure()`, `ipu_pre_update()`, `ipu_pre_update_pending()`, and `ipu_pre_get_baddr()`.
- `ipu_pre_drv` is a platform driver matching `fsl,imx6qp-pre`.

## Control Flow
Probe maps registers, gets the AXI clock, obtains the `fsl,iram` gen_pool, allocates a fixed maximum IRAM buffer, enables the clock, registers the PRE in the global list, and increments availability. `ipu_pre_lookup_by_phandle()` finds a PRE by device-tree phandle and creates a device link to the consumer.

`ipu_pre_get()` takes an idle engine out of reset, writes default handshake/shadow-update behavior, and marks it in use. `ipu_pre_configure()` programs current/next input buffer addresses, prefetch input controls, input size, pitch, store controls, output size/pitch, IRAM store address, tile modifier controls, and finally enables repeat+engine with shadow update. `ipu_pre_update()` updates next buffer and modifier, waits for a safe store-engine Y-block window, then triggers a shadow update. `ipu_pre_put()` resets the engine and clears use state.

## Dependencies
The file depends on DRM fourcc format/modifier helpers, clocks, genalloc IRAM, device-tree phandles, platform devices, and `<video/imx-ipu-v3.h>`. It is built only when `CONFIG_DRM` is set by the Makefile.

## Integration Points
`ipu-prg.c` allocates and configures PRE instances for PRG channels. `ipu-common.c` registers `ipu_pre_drv` before the core IPU driver in DRM builds. PRE output buffer addresses are passed to PRG via `ipu_pre_get_baddr()`.

## Risks
- PRE instances are tracked in a global list; consumers assume probe ordering or defer until the phandle target appears.
- `ipu_pre_get()` is not protected by a local mutex, so callers must serialize allocation.
- Safe-window update polling has a fixed 500 * 10 us limit and only warns on timeout, leaving the previous state potentially active.
- Only single-buffer tiled formats are configured; unsupported tiling layouts would need new `IPU_PRE_TPR_CTRL` handling.
- The IRAM allocation is fixed at maximum width * 8 scanlines * 4 bytes; changes to max width or pixel depth affect memory pressure.

## Test/Build Signals
Build signals require `CONFIG_DRM` and `GENERIC_ALLOCATOR`. Runtime signals include successful PRE probe, available PRE count, successful phandle lookup by PRG, no IRAM allocation failure, no safe-window timeout warnings during page flips/modifier changes, and correct scanout for linear, Vivante tiled, and Vivante super-tiled single-plane buffers.
