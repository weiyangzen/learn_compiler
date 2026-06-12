# Research: sources/linux/sound/arm/pxa2xx-ac97-regs.h

## Purpose
`pxa2xx-ac97-regs.h` defines register offsets and bit fields for the PXA2xx AC97 controller used by the PXA low-level AC97 helper.

## Important APIs/Data Structures
- Control registers: `POCR`, `PICR`, `MCCR`, `MOCR`, and `MICR` with FIFO error/service-request interrupt enable bits.
- `GCR` global control bits cover DMA mode, completion interrupts, codec-ready interrupts, AC-link shutoff, warm/cold reset, GPIO interrupt enable, and PXA3xx clock bypass.
- Status registers include PCM, mic, modem, and global status bits such as FIFO errors, service requests, end-of-chain, command/status done, codec ready, resume, and AC-link off done.
- FIFO data registers include `PCDR`, `MCDR`, and `MODR`.
- Codec access windows define primary/secondary audio and modem codec register bases.

## Control Flow
This header has no executable flow. `pxa2xx-ac97-lib.c` uses the offsets to calculate MMIO addresses, issue codec register transactions, manage reset, poll completion bits, and clear status/interrupt conditions.

## Dependencies
- Included by PXA AC97 support code.
- Some bit definitions depend on `CONFIG_PXA3xx`.
- AC97 codec register numbers from ALSA code are shifted into the codec access windows by the implementation.

## Integration Points
- `PAC_REG_BASE`, `SAC_REG_BASE`, `PMC_REG_BASE`, and `SMC_REG_BASE` are central to selecting primary/secondary audio or modem codec space.
- `GSR_CDONE` and `GSR_SDONE` drive wait queue completion in the AC97 helper.
- `MISR_EOC`, `PISR_EOC`, and `MCSR_EOC` are cleared as part of PXA27x interrupt errata handling.

## Risks
- Register offsets are SoC-specific; using them outside matching PXA AC97 hardware would corrupt unrelated MMIO.
- Several fields have active-low or inverted semantics, especially cold reset and non-DMA enable.
- Conditional PXA3xx bits must match the build target.

## Test/Build Signals
- Compile coverage comes from `pxa2xx-ac97-lib.c`.
- Runtime validation is successful codec read/write completion and reset ready bits in `GSR`.
- Errata-sensitive tests should verify no spurious unhandled interrupts remain after PXA27x status clearing.
