# Research: sources/linux/sound/isa/gus/gus_main.c

## Purpose

`gus_main.c` is the shared lifecycle and initialization core for Gravis UltraSound GF1-family cards. It allocates `struct snd_gus_card`, owns common ISA resources, initializes GF1 hardware, detects memory/version/features, wires timers/memory/controls, implements suspend/resume, and exports shared GF1 symbols.

## Important APIs/Data Structures

- `snd_gus_create()` allocates and registers the low-level GF1 device, requests I/O regions, IRQ, DMA channels, initializes locks, and stores core card parameters.
- `snd_gus_initialize()` performs hardware startup, version/feature checks, memory initialization, timers, default voices, mixer/control setup, and proc memory setup.
- `snd_gus_suspend()` and `snd_gus_resume()` coordinate PCM, DMA, UART, timers, and GF1 hardware state across power events.
- Internal helpers include `snd_gus_free()`, `snd_gus_detect_memory()`, `snd_gus_init_dma_irq()`, and `snd_gus_check_version()`.
- Exports provide GF1 register, voice, mixer, PCM, rawmidi, DRAM, volume, and memory allocation APIs to board and synth modules.

## Control Flow

Board drivers call `snd_gus_create()` with resource choices. The function allocates the card state, requests the SB and synth I/O regions, optionally requests the GF1 IRQ, requests DMA1 and DMA2, normalizes voice/PCM channel counts, and registers a low-level ALSA device with a free callback.

After board-specific detection, `snd_gus_initialize()` programs DMA/IRQ latch registers, checks GF1 version/flags, starts the hardware, detects onboard memory for plain GF1 cards, initializes the memory allocator, timers, default interrupt handlers, optional debug/proc entries, and visible controls. Free and suspend paths reverse or quiesce those pieces.

## Dependencies

- Uses ISA I/O regions, IRQ, DMA, delay, module, and ALSA low-level device APIs.
- Depends on all shared GUS helper files for reset, I/O, IRQ, timers, memory, proc, DMA, mixer, PCM, UART, and volume conversion.
- Board drivers provide resource choices and board-specific detection before invoking full initialization.

## Integration Points

- Board drivers `gusclassic.c`, `gusextreme.c`, `gusmax.c`, and `interwave.c` all create and initialize `struct snd_gus_card` through this file.
- Shared functions are exported for `snd-gus-synth` and board modules.
- Card free hooks release requested ports, IRQs, and DMA channels and stop GF1 hardware.

## Risks

- Resource ownership is split between shared GF1 code and board-specific combined devices; negative IRQ values are used by some boards to delay IRQ request.
- Memory detection writes test bytes into GF1 DRAM and assumes plain GF1 bank layout; InterWave uses a different detector in `interwave.c`.
- Initialization order matters because interrupt handlers and default voices must be ready before enabling hardware sources.
- Exported APIs form an external module ABI inside ALSA; signature or semantic changes can break synth users.

## Test/Build Signals

- Build every GUS board module and the synth users of exported symbols.
- Probe should report resource conflicts cleanly and free partial allocations on failures.
- Runtime tests should cover initialization, PCM, rawmidi, timers, mixer controls, and suspend/resume.
- Memory detection failures log "without onboard DRAM" for invalid or unsupported hardware.
