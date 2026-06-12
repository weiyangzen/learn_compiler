# Research: sources/linux/drivers/media/pci/cx18/cx18-av-firmware.c

## Purpose
This file loads and verifies the integrated A/V decoder firmware `v4l-cx23418-dig.fw`, then programs decoder audio/video output registers so the decoder can feed the encoder and audio paths correctly.

## Important APIs/Data Structures
`cx18_av_loadfw()` is the external entry point. `cx18_av_verifyfw()` rereads the decoder download control register stream to validate the image. Local constants describe the CX18 audio enable register and AI1 mux bit values. The file uses `struct firmware`, `struct cx18`, and the embedded `cx18_av_state.sd` for logging.

## Control Flow
`cx18_av_loadfw()` requests firmware, performs up to five full-image retries, and for each byte performs bounded MMIO write/read retries through `CXADEC_DL_CTL`. After the image is written, it exits upload mode, verifies the load, releases the decoder 8051 when verification succeeds, configures decoder pin/I2S registers, toggles the AI1 mux, enables auto audio standard detection, releases firmware, and returns status.

## Dependencies
It depends on Linux firmware loading, `cx18-io.h` MMIO helpers, and register definitions/prototypes from `cx18-av-core.h` via `cx18-driver.h`. It also reads/writes the top-level CX18 audio enable register with `cx18_read_reg()` and `cx18_write_reg_expect()`.

## Integration Points
The first-open initialization path calls the A/V subdevice `load_fw` operation after main CPU/APU firmware is loaded. The decoder firmware must be ready before analog capture, audio routing, and VBI slicing are expected to work.

## Risks
Firmware loading is sensitive to MMIO reliability and register side effects. The retry logic tolerates byte errors but still fails on unrecoverable address mismatches. A missing firmware file disables the decoder path. The AI1 mux toggle is hardware-specific; incorrect ordering can leave audio disconnected.

## Test/Build Signals
Build requires the firmware API and decoder register symbols. Runtime logs should show `loaded v4l-cx23418-dig.fw` and, ideally, `verified load`. Failure logs mention missing firmware, verification mismatch, or inability to load after retries.
