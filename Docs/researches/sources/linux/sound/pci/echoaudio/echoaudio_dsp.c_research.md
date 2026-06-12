# Research: sources/linux/sound/pci/echoaudio/echoaudio_dsp.c

## Purpose
This file is the generic low-level DSP library used by Echoaudio ALSA PCI cards after a board wrapper has selected a card family and feature set with preprocessor macros. It owns DSP command handshakes, firmware loading, ASIC loading hooks, mixer state restoration, transport start/stop, interrupt service, pipe allocation, and scatter-gather list construction.

## Important APIs/Data Structures
Important entry points are `wait_handshake()`, `send_vector()`, `write_dsp()`, `read_dsp()`, `load_firmware()`, `restore_dsp_settings()`, `set_audio_format()`, `start_transport()`, `pause_transport()`, `stop_transport()`, `service_irq()`, `allocate_pipes()`, `free_pipes()`, and `sglist_*()`. The central data structures are `struct echoaudio`, `struct comm_page`, `struct audiopipe`, `struct sg_entry`, and board-provided functions such as `load_asic()`, `set_sample_rate()`, `set_input_clock()`, and optional vmixer/MIDI functions.

## Control Flow
Initialization starts with `init_dsp_comm_page()`, then board code calls `load_firmware()`. Firmware loading requests the selected DSP image, sends a DSP reset, streams code blocks through `write_dsp()`, writes the communication page address, reads a serial-number sequence, and then calls board-specific `load_asic()`. Runtime control waits for the DSP handshake, updates fields in `comm_page`, clears the handshake, and sends a vector command. Transport uses bitmasks for pipe groups and updates `active_mask`. Interrupt service checks `CHI32_STATUS_IRQ`, optionally drains MIDI bytes, acknowledges the DSP interrupt, and returns whether the IRQ belonged to this card.

## Dependencies
This file depends on constants and `struct comm_page` layout from `echoaudio_dsp.h`, board macros such as `ECHOCARD_HAS_ASIC`, `ECHOCARD_HAS_VMIXER`, `ECHOCARD_HAS_MONITOR`, and `DSP_56361`, and helper APIs supplied by the surrounding Echoaudio driver such as `get_firmware()`, `free_firmware()`, `get_dsp_register()`, `set_dsp_register()`, `clear_handshake()`, and bus/pipe count helpers.

## Integration Points
Board files include this C file directly after their board-specific DSP implementation, so its static functions are compiled into each card module with different macro gates. It integrates with ALSA PCM via pipe allocation, format programming, DMA position counters, and scatter-gather tables; with raw MIDI via `midi_service_irq()` when enabled; and with firmware loading via `MODULE_FIRMWARE` declarations in the board wrapper files.

## Risks
The main risks are hardware timeout paths, strict little-endian `comm_page` layout, macro-dependent compilation, and failure to maintain lock/handshake ordering. `init_dsp_comm_page()` explicitly rejects a changed `struct comm_page` offset, showing that structure packing is ABI-like for the DSP firmware. Firmware reload resets ASIC state and can leave `bad_board` true on errors.

## Test/Build Signals
Build coverage comes from compiling each board wrapper that includes this file. Useful runtime signals are DSP timeout errors, `bad_board` transitions, firmware request failures, ASIC status failures, and ALSA PCM transport behavior. No standalone unit-test seam is visible in this file.
