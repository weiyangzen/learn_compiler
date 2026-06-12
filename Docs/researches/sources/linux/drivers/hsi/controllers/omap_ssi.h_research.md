# Research: sources/linux/drivers/hsi/controllers/omap_ssi.h

## Purpose
This header defines the private data structures and shared declarations used by the OMAP SSI controller core and port implementation.

## Important APIs/Data Structures
- `SSI_MAX_CHANNELS`, `SSI_MAX_GDD_LCH`, and `SSI_BYTES_TO_FRAMES()` define controller limits and DMA frame conversion.
- `struct omap_ssm_ctx` stores saved synchronous serial module context for TX or RX: mode, channels, frame size, timeout or TX arbitration/divisor.
- `struct omap_ssi_port` stores per-HSI-port state: mapped SST/SSR registers, DMA addresses, wake GPIO/IRQ, queue heads, error work, locks, runtime PM shadow context, wake reference count, and port ID.
- `struct gdd_trn` tracks one active GDD DMA logical channel by HSI message and current scatterlist.
- `struct omap_ssi_controller` stores controller-wide SYS/GDD mappings, clock, GDD IRQ/tasklet, GDD channel state, lock, clock notifier, maximum speed, context, port array, and debugfs root.
- Declares `omap_ssi_port_update_fclk()` and the port platform driver `ssi_port_pdriver`.

## Control Flow
- The core controller allocates and fills `struct omap_ssi_controller`, then allocates the `port` pointer array.
- Each port probe fills one `struct omap_ssi_port`, installs it in the controller port array, and assigns HSI port callbacks.
- DMA completion and transfer setup communicate through `omap_ssi_controller.gdd_trn`.
- Clock-rate changes call `omap_ssi_port_update_fclk()` for each registered port so the saved divisor and hardware divisor stay aligned.

## Dependencies
- Includes Linux device, module, platform-device, GPIO consumer, interrupt, IO, and HSI framework headers.
- Depends on `struct hsi_controller`, `struct hsi_port`, `struct hsi_client`, and `struct hsi_msg` definitions from the HSI core API.
- The register offsets and bit definitions used with these structures are in `omap_ssi_regs.h`.

## Integration Points
- Shared by `omap_ssi_core.c` and `omap_ssi_port.c`.
- Exposes the port platform driver to the core file so one module can register/unregister both drivers.
- Provides the persistent context fields consumed by runtime PM suspend/resume in both controller and port code.

## Risks
- Queue arrays are fixed at `SSI_MAX_CHANNELS`; setup paths must ensure hardware channel counts do not exceed this limit.
- `SSI_WAKE_EN` is a bit index into `flags`, so adding flags must avoid collisions.
- `gdd_trn` is protected by the controller lock in critical paths; bypassing that lock risks double allocation or stale DMA completion.
- Debugfs fields are conditional; code must remain guarded by `CONFIG_DEBUG_FS`.

## Test/Build Signals
- Compile failures in either OMAP SSI source file often indicate mismatched structure fields or missing shared declarations here.
- Runtime PM context restore correctness depends on the shadow fields in `omap_ssi_port` and `omap_ssi_controller` being updated whenever hardware registers are changed.
