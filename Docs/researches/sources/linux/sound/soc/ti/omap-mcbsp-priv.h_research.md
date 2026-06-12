# Research: sources/linux/sound/soc/ti/omap-mcbsp-priv.h

## Purpose
This private header defines the OMAP McBSP register map, bit fields, internal state structures, read/write helpers, and sidetone internal APIs used by the McBSP CPU DAI and sidetone implementation.

## Important APIs/Data Structures
`struct omap_mcbsp_reg_cfg` is the cached register configuration written during DAI setup. `struct omap_mcbsp` stores device, clock, MMIO/DMA bases, IRQs, platform data, sidetone data, register cache, DMA data, FIFO thresholds, runtime format/clock/latency state, and PM QoS request. Inline `omap_mcbsp_write()` and `omap_mcbsp_read()` abstract 16-bit versus 32-bit register access and maintain the register cache.

## Control Flow
The header itself does not execute, but its helpers are used on every McBSP register access. Macros such as `MCBSP_WRITE`, `MCBSP_READ`, and `MCBSP_READ_CACHE` convert symbolic register names to enum offsets. The exported internal sidetone prototypes allow the main driver to initialize/start/stop sidetone support.

## Dependencies
It depends on `linux/platform_data/asoc-ti-mcbsp.h` for platform data and on core kernel bit macros/types through including users. Register layout depends on platform `reg_step` and `reg_size`.

## Integration Points
`omap-mcbsp.c` uses this header for all hardware control. `omap-mcbsp-st.c` uses the same state and register helpers to coordinate sidetone enable with McBSP start/stop. Public machine drivers include `omap-mcbsp.h`, while this file remains private to the implementation.

## Risks
Register cache correctness is critical because start/stop and IRQ clearing use cached values. The same enum covers OMAP1/2 and OMAP2430+ layouts, so platform data must supply correct register size/step. Misusing cached reads for live status registers would produce stale behavior.

## Test/Build Signals
Compile success validates macro names used by McBSP source files. Runtime confirmation is indirect through McBSP DAI probe, register dumps, stream start/stop, FIFO threshold control, and sidetone operation.
