# Research: sources/linux/drivers/staging/media/meson/vdec/vdec_1.c

## Purpose
This file implements the `amvdec_ops` backend for the Meson VDEC_1 hardware block, used for MPEG-family/H.264-era decoding. It powers the block, loads firmware into IMEM, configures the stream buffer/VIFIFO, coordinates codec startup/shutdown, and exposes VDEC_1-specific ESParser and FIFO-level hooks.

## Important APIs/Data Structures
- AO register constants define power sleep/isolation bits for VDEC_1, including SM1-specific variants.
- `MC_SIZE` defines the base firmware microcode copy size loaded by IMEM DMA.
- `vdec_1_load_firmware()` requests firmware, copies the base microcode to coherent memory, DMA-loads it into IMEM, and passes remaining firmware bytes to codecs that need extended firmware.
- `vdec_1_stbuf_power_up()` programs the VLD/VIFIFO stream buffer around the session's VIFIFO allocation.
- `vdec_1_ops` exports start, stop, ESParser configuration, and VIFIFO level callbacks.

## Control Flow
Start raises the VDEC_1 clock to 666 MHz, enables the clock, powers and de-isolates the block through AO regmap bits, resets DOS/VDEC registers, enables memories/clocks, powers the stream buffer, loads firmware, calls the selected codec start callback, enables mailbox IRQs, configures two-plane output for NV12M, starts the firmware processor, and returns. Failure after hardware start jumps to a private stop path and disables the clock. Stop halts firmware processors, masks mailbox IRQs, resets hardware, re-enables isolation, powers memories and block off, calls codec stop if private state exists, and disables the clock.

## Dependencies
The file depends on Linux firmware and clock APIs, AO regmap access through the core, register helpers, DOS register definitions, and codec ops selected in `amvdec_session`. It assumes session VIFIFO memory is already allocated by the core.

## Integration Points
`vdec.c` calls `vdec_1_ops.start()` during stream startup and `stop()` during streamoff/poweroff. ESParser uses `conf_esparser()` and `vififo_level()` through the selected format's engine ops. Codec implementations rely on VDEC_1 to load base firmware and call their extended firmware/start callbacks.

## Risks
Firmware loading uses a static `mc_addr`/`mc_addr_map` inside the function even though each call allocates/frees them; this is unnecessary and would be unsafe if concurrent sessions were allowed. The IMEM DMA wait is a tight polling loop with no delay. Power/isolation sequences are revision-sensitive. If `codec_ops->load_extended_firmware()` fails, base firmware was already loaded and hardware must be stopped cleanly. Output plane configuration only distinguishes NV12M versus other formats through one bit.

## Test/Build Signals
Runtime signals include firmware request success, firmware size >= 16 KiB, IMEM DMA completion, VIFIFO pointer/level behavior, mailbox IRQ delivery, and successful decode with codecs using `vdec_1_ops`. Suspend/streamoff should leave clocks disabled and block powered down.
