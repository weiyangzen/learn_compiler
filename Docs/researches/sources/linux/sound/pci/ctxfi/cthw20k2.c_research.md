# Research: sources/linux/sound/pci/ctxfi/cthw20k2.c

## Purpose
This file implements the Creative 20k2 hardware-access object used by the ctxfi driver. It turns generic `struct hw` operations into register writes, control-block allocation, SRC/SRCIMP/amixer/DAIO programming, timer IRQ control, card startup/shutdown, PLL setup, codec initialization, and model-specific GPIO handling.

## Important APIs and Data Structures
The central data structure is `struct hw20k2`, which embeds `struct hw` and stores I2C state plus the selected microphone source. The file defines several hardware-shaped control blocks: `src_rsc_ctrl_blk`, `src_mgr_ctrl_blk`, `srcimp_mgr_ctrl_blk`, `amixer_rsc_ctrl_blk`, `dai_ctrl_blk`, `dao_ctrl_blk`, and `daio_mgr_ctrl_blk`. The exported constructors are `create_20k2_hw_obj()` and `destroy_20k2_hw_obj()`. The static `ct20k2_preset` vtable binds all generic `struct hw` callbacks to 20k2-specific implementations.

## Control Flow
Resource functions allocate a control block, update bitfields with `set_field()`, mark dirty flags, and later commit only dirty registers. SRC commits also program parameter mixer entries and zero buffers when requested. Card initialization flows through `hw_card_init()`: start PCI/MMIO, initialize PLL, auto-init the chip, clear pending interrupts, configure GPIO, enable the audio ring, initialize transport virtual memory, DAIO, DAC, and ADC, then enable audio-ring input. Interrupts enter `ct_20k2_interrupt()`, read `GIP`, invoke the higher-level callback if installed, acknowledge status, and return an IRQ result.

## Dependencies
The file includes `cthw20k2.h` and `ct20k2reg.h`, and depends on the generic `struct hw` contract from ctxfi hardware code. It uses Linux PCI, DMA mask, MMIO, IRQ, delay, and allocation APIs. It is called by the higher-level ATC/resource layers through the function pointers installed in `ct20k2_preset`.

## Integration Points
`xfi.c` and the ATC creation path select this implementation for 20k2 cards. `ctsrc.c`, mixer/resource code, DAIO code, and `cttimer.c` call into the `struct hw` callbacks supplied here. The timer callbacks `set_timer_irq`, `set_timer_tick`, and `get_wc` allow `cttimer.c` to use the native X-Fi interval timer. Model-specific capability callbacks feed `ctmixer.c` control creation.

## Risks
Hardware state is managed through many dirty flags and direct register offsets, so missed dirty bits or wrong bit masks can silently desynchronize software and device state. I2C codec setup uses polling and fixed delays; failures can be hard to diagnose. `destroy_20k2_hw_obj()` frees the embedded `struct hw` pointer as if it were the allocation base; this depends on `struct hw` being the first field of `struct hw20k2`. GPIO and codec paths are model-sensitive and could regress specific boards.

## Test and Build Signals
Build coverage comes from compiling the ctxfi PCI driver with 20k2 support. Runtime signals include successful PCI probe, no PLL or auto-init errors, IRQ registration, functional PCM playback/capture, working mixer controls, and absence of interrupt storms or MMIO faults.
