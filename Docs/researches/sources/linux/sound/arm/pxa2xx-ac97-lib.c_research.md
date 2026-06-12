# Research: sources/linux/sound/arm/pxa2xx-ac97-lib.c

## Purpose
`pxa2xx-ac97-lib.c` provides exported low-level AC97 controller support for Intel/Marvell PXA SoCs. It implements codec register read/write, warm/cold reset sequences for PXA25x/PXA27x/PXA3xx, interrupt completion handling, clock/resource setup, PM hooks, and modem-status accessors.

## Important APIs/Data Structures
- Exported register accessors: `pxa2xx_ac97_read()` and `pxa2xx_ac97_write()`.
- Exported reset helpers: `pxa2xx_ac97_try_warm_reset()`, `pxa2xx_ac97_try_cold_reset()`, and `pxa2xx_ac97_finish_reset()`.
- Exported lifecycle helpers: `pxa2xx_ac97_hw_probe()`, `pxa2xx_ac97_hw_remove()`, and optional suspend/resume helpers.
- Exported status helpers: `pxa2xx_ac97_read_modr()` and `pxa2xx_ac97_read_misr()`.
- Global state includes `car_mutex`, `gsr_wq`, `gsr_bits`, AC97 clocks, reset GPIO data, and `ac97_reg_base`.
- `pxa2xx_ac97_irq()` captures GSR bits, wakes waiters, and clears PXA27x spurious modem/PCM end-of-chain status.

## Control Flow
Hardware probe maps MMIO, obtains optional reset GPIO data, configures PXA27x reset workaround state, obtains clocks, enables the main AC97 clock, gets the platform IRQ, and installs the AC97 IRQ handler. Read/write operations serialize on `car_mutex`, select the correct primary/secondary audio or modem register window, clear completion bits, issue the bus transaction, then wait on `gsr_wq` for SDONE or CDONE with short timeouts.

Reset helpers dispatch to CPU-family-specific warm/cold sequences, then poll GSR for primary or secondary codec ready. PM suspend shuts off the AC-link and disables the clock; resume re-enables the clock. Remove shuts down the link, frees IRQ, releases clocks, and clears global pointers.

## Dependencies
- PXA CPU identification helpers and PXA27x AC97 reset configuration.
- Platform resources, clocks, GPIO descriptor APIs, MMIO, IRQs, wait queues, and delays.
- AC97 register offsets from `pxa2xx-ac97-regs.h`.

## Integration Points
- Exported symbols are consumed by PXA AC97 platform or ASoC drivers.
- Kbuild links this file into `snd-pxa2xx-lib` when `SND_PXA2XX_LIB_AC97` is enabled.
- The reset GPIO may come from device tree or legacy PXA27x GPIO 113.

## Risks
- Global singleton state means this helper assumes one active controller instance.
- PXA27x hardware errata require hybrid interrupt/timeout waits and reset GPIO workarounds.
- Slot 12 modem reads can hang the controller, so register-window selection must stay conservative.
- Clock and IRQ cleanup paths must match partial probe failures.

## Test/Build Signals
- Build matrix should cover PXA25x, PXA27x, and PXA3xx conditionals.
- Runtime logs include read/write timeout messages and warm/cold reset timeout messages.
- Probe should validate MMIO resource, AC97CLK, optional AC97CONFCLK, reset GPIO, and IRQ availability.
