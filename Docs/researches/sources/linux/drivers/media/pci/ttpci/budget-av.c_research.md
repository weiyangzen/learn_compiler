# Research: sources/linux/drivers/media/pci/ttpci/budget-av.c

## Purpose
This file implements the `budget-av` SAA7146 budget DVB driver variant for cards with analog video input and optional CI. It initializes the common budget DVB core, optional SAA7113 analog capture support, a DVB CA interface, board-specific demodulator/tuner frontends, MAC address reading, IRQ handling, and PCI extension registration.

## Important APIs and Data Structures
`struct budget_av` wraps `struct budget` with a V4L2 `video_device`, current analog input, SAA7113 presence flag, CI work/status/CA state, and a `reinitialise_demod` flag.

CI operations are implemented through `struct dvb_ca_en50221` callbacks: attribute memory access, CAM control access, slot reset/shutdown, TS enable, and slot polling.

Analog input support uses `saa7113_init()`, `saa7113_setinput()`, `knc1_inputs`, and `vv_data` with `saa7146_vv` callbacks.

Frontend support is table-driven by PCI subsystem device IDs. `frontend_init()` attaches STV0299, STB0899, TDA10021, TDA10023, TDA10046, DVB PLL, TUA6100, or TDA8261 components depending on the board.

## Control Flow
`budget_av_attach()` allocates state, calls `ttpci_budget_init()`, programs SAA7146 stream registers, probes/initializes SAA7113 and optional V4L2 analog capture, programs PCI burst timing, reads the MAC from I2C EEPROM, sets DVB adapter private data, calls `frontend_init()`, initializes CI, and installs budget hooks.

CI access selects attribute or I/O memory with GPIO 1, uses DEBI reads/writes at `DEBICICAM`, and shuts down the slot on timeout. Slot reset toggles GPIOs for Vcc/card enable and may reinitialize the demodulator before routing TS through video port B. TS enable switches to video port A.

`ciintf_poll_slot_status()` combines GPIO card-detect probing and cautious DEBI probing to handle CAMs with unreliable detect behavior. It transitions slot status through none, present, reset, and ready.

`budget_av_irq()` delegates MASK_10 transport interrupts to the common budget handler. Detach unregisters analog capture, releases CI, unregisters/detaches the frontend, deinitializes the budget core, and frees state.

## Dependencies
The file depends on `budget.h`, SAA7146 core and video-vv support, DVB CA EN50221, Linux I2C, V4L2, workqueues, and many DVB frontend/tuner headers selected by Kconfig.

## Integration Points
The PCI table and `saa7146_extension` register this driver with the SAA7146 framework. The common budget core supplies DVB adapter, I2C adapter, DEBI helpers, IRQ10 handler, and TS port switching. V4L2 analog capture is optional and only registered when SAA7113 is detected. CI status is exposed through DVB CA.

## Risks
The file supports many board IDs with subtly different GPIO, tuner, demod, and CI requirements; regressions may affect only one subsystem ID. CI probing intentionally avoids some reads because they break some CAMs, making detection behavior delicate. Some initialization failures after partial analog setup have manual cleanup paths that must remain balanced. Frontend attach failures log an error but allow driver attach to continue without a frontend.

## Test and Build Signals
Build coverage requires `CONFIG_DVB_BUDGET_AV`, `VIDEO_SAA7146_VV`, `VIDEO_DEV`, and the selected frontend/tuner headers. Runtime signals include successful SAA7146 extension registration, DVB frontend registration for supported subsystem IDs, optional `/dev/video*` analog capture with Composite/S-Video inputs, MAC address reading or zero fallback, CI initialization, CAM insertion/ejection handling, and MASK_10 transport IRQ processing.
