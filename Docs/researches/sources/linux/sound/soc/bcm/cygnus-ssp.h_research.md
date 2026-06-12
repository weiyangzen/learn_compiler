# Research: sources/linux/sound/soc/bcm/cygnus-ssp.h

## Purpose
This header defines the shared Broadcom Cygnus audio state used by the Cygnus SSP DAI driver and Cygnus PCM platform driver. It centralizes port limits, mode constants, ring-buffer register descriptors, per-port runtime state, global audio device state, and cross-file function prototypes.

## Important APIs and Data Structures
The header defines port-count constants such as `CYGNUS_MAX_PLAYBACK_PORTS`, `CYGNUS_MAX_CAPTURE_PORTS`, `CYGNUS_MAX_I2S_PORTS`, and `CYGNUS_MAX_PORTS`, plus mode constants `CYGNUS_SSPMODE_I2S`, `CYGNUS_SSPMODE_TDM`, and `CYGNUS_SSPMODE_UNKNOWN`.

`struct ringbuf_regs` describes a hardware ring-buffer register bank with read, write, base, end, and free/full mark offsets plus cached period and buffer sizes. `RINGBUF_REG_PLAYBACK(num)` and `RINGBUF_REG_CAPTURE(num)` build these descriptors from register-offset macros defined in `cygnus-pcm.c`.

`struct cygnus_ssp_regs` stores all per-port SSP register offsets used by `cygnus-ssp.c`. `struct cygnus_track_clk` tracks playback/capture stream intent and whether corresponding clocks are prepared. `struct cygnus_aio_port` is the per-DAI state container: port number, mode, master/slave state, stream state, clocks, register descriptors, current playback/capture substreams, and a back-pointer to `struct cygnus_audio`. `struct cygnus_audio` stores all port state plus IRQ, MMIO bases, device pointer, audio clocks, active-port count, and VCO rate.

The header declares `cygnus_ssp_set_custom_fsync_width()`, `cygnus_soc_platform_register()`, and `cygnus_soc_platform_unregister()`.

## Control Flow
The header does not execute control flow directly. Its structures form the handoff between probe-time SSP setup, DAI callbacks, PCM callbacks, and IRQ servicing. `cygnus-ssp.c` initializes `cygnus_audio` and `cygnus_aio_port`; `cygnus-pcm.c` later reads those fields to configure ring buffers and report periods.

## Dependencies
This file assumes Linux kernel types such as `u32`, `bool`, `struct clk`, `struct device`, and `void __iomem` are visible through including C files. The ring-buffer macros depend on register-offset macro names like `SRC_RBUF_0_RDADDR_OFFSET` being defined before macro expansion at use sites.

## Integration Points
The declared platform registration functions are implemented by `cygnus-pcm.c` and called by `cygnus-ssp.c`. The custom frame-sync helper is implemented and exported by `cygnus-ssp.c` for machine drivers or other in-kernel users. `struct cygnus_aio_port` is stored as ASoC DAI DMA data, making it the link between DAI format/clock setup and PCM buffer/interrupt handling.

## Risks
The macro-generated ring-buffer descriptors depend on token pasting against offsets defined outside the header; moving macro usage to another compilation unit without those definitions would fail. `CYGNUS_MAX_PORTS` equals playback-port count, so global port arrays include the SPDIF output port but capture loops must use the smaller capture constant. The header contains a duplicate prototype for `cygnus_ssp_set_custom_fsync_width()`, which is harmless but noisy.

## Test and Build Signals
The build signal is successful compilation of both Cygnus source files against this header. Runtime validation is indirect: per-port DAI state is correctly shared, ring-buffer offset macros expand to the intended source/destination banks, and custom frame-sync users link against the exported symbol.
