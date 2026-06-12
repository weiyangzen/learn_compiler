# Research: sources/linux/drivers/media/i2c/cx25840/cx25840-core.c

## Purpose
This is the central CX25840-family V4L2 I2C subdevice driver implementation. It performs device identification, low-level register access, chip initialization, video standard and input routing, tuner/audio/video/VBI/pad operation registration, interrupt dispatch, and module registration.

## Important APIs and Data Structures
The file exports low-level register helpers `cx25840_write()`, `cx25840_write4()`, `cx25840_read()`, `cx25840_read4()`, `cx25840_and_or()`, `cx25840_and_or4()`, and `cx25840_std_setup()` for the other CX25840 files. The central state is `struct cx25840_state` from `cx25840-core.h`.

Important operation tables are `cx25840_core_ops`, `cx25840_tuner_ops`, `cx25840_audio_ops`, `cx25840_video_ops`, `cx25840_vbi_ops`, `cx25840_pad_ops`, and the aggregate `cx25840_ops`. Probe creates V4L2 controls for brightness, contrast, saturation, hue, and, for non-CX2583x chips, audio volume, mute, balance, bass, and treble.

## Control Flow
Low-level I2C helpers encode 16-bit register addresses and perform one-byte or four-byte transfers. `cx25840_probe()` verifies SMBus byte-data support, reads device ID registers, derives the model enum, allocates state, initializes the V4L2 subdevice and optional media pads, sets defaults, creates controls, reads platform data, and probes IR support.

Runtime video flow is centered on `set_v4lstd()`, `cx25840_std_setup()`, `cx23888_std_setup()`, `set_input()`, and `input_change()`. Standards set format and timing registers, inputs program mux/ADC/DIF/audio routing registers, and changes trigger audio path reconfiguration. Core ops expose reset and firmware-load entry points; `cx25840_load_fw()` initializes the chip on first use by calling reset. Interrupt service dispatch is limited to CX2388x AV cores and delegates IR handling to `cx25840-ir.c` when applicable.

## Dependencies
The file depends on Linux kernel, module, slab, delay, math64, I2C, V4L2, `<media/drv-intf/cx25840.h>`, and the internal header. It also depends on sibling files for audio controls, firmware loading, VBI operations, and IR operations through declarations in `cx25840-core.h`.

## Integration Points
The driver registers as I2C device `cx25840`. Bridge drivers use the V4L2 subdevice operations to set standards, route video and audio inputs, configure tuner audio mode, load firmware, stream audio/video, query signal status, set pad format, configure I/O pins, and service interrupts. Kbuild links this file with audio, firmware, VBI, and IR support into one module.

## Risks
The driver supports multiple related chips with many model-specific register paths, so regression risk is high when changing shared helpers or routing code. Probe has fallback identification logic for CX2388x parts because they lack a simple ID register. Many initialization and routing sequences are hard-coded register scripts with limited error checking. Firmware loading is delayed and required for correct audio autodetection, so callers that never invoke reset/load-fw may get degraded audio.

## Test and Build Signals
Build signals include successful compilation and linkage of the composite `cx25840` object and no unresolved references to sibling-file functions. Runtime signals include correct model detection logs, successful control creation, standard switching across NTSC/PAL/SECAM variants, stable input routing for composite/S-Video/component/DIF paths, firmware load logs when requested, valid tuner status, and IRQ handling that clears video/audio/IR status bits on CX2388x hardware.
