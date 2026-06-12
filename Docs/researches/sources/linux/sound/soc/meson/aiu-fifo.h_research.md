# Research: sources/linux/sound/soc/meson/aiu-fifo.h

## Purpose
This header declares the shared AIU FIFO state and helper APIs used by the AIU I2S and SPDIF FIFO DAI implementations. It defines the private FIFO descriptor that per-DAI probe code fills and the common PCM/DAI callbacks used by `aiu-fifo.c`.

## Important APIs and Data Structures
`struct aiu_fifo` stores the FIFO's `snd_pcm_hardware` descriptor, memory-register offset, FIFO block size, peripheral clock, and IRQ. Declared APIs include DAI probe/remove, pointer, trigger, prepare, hw_params, startup, shutdown, and `pcm_new` helpers.

## Control Flow
The header has no runtime control flow. It establishes the contract where a specific FIFO DAI allocates an `aiu_fifo`, fills hardware-specific fields, and then delegates common operations to `aiu-fifo.c`.

## Dependencies
The header forward-declares ALSA, ASoC, platform, and clock types so implementation files can include it without forcing full type definitions in the header itself.

## Integration Points
`aiu-fifo.c` implements these prototypes. `aiu-fifo-i2s.c` and `aiu-fifo-spdif.c` consume them. `aiu.h` references the I2S/SPDIF FIFO DAI probe functions and DAI ops that ultimately rely on this structure.

## Risks
The common code assumes all fields in `struct aiu_fifo` are initialized by the per-DAI probe before runtime operations. A wrong `mem_offset`, `fifo_block`, clock, or IRQ assignment would affect DMA programming, constraints, and interrupt handling. Header changes have ABI-like impact across the AIU composite module.

## Test and Build Signals
Build signals include all AIU FIFO translation units compiling with matching prototypes. Runtime signals include both I2S and SPDIF FIFO DAIs successfully allocating and freeing `struct aiu_fifo`, applying the correct PCM hardware constraints, and using the expected IRQ and pclk.
