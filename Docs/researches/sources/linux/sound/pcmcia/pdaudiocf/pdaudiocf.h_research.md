# Research: sources/linux/sound/pcmcia/pdaudiocf/pdaudiocf.h

## Purpose

`pdaudiocf.h` is the shared private header for the Sound Core PDAudioCF driver. It defines device register offsets, bit masks, chip status flags, the per-card state object, inline I/O helpers, and cross-file prototypes used by the PCMCIA, core, IRQ, and PCM implementation files.

## Important APIs and Data Structures

- Register offsets include `PDAUDIOCF_REG_MD`, `WDP`, `RDP`, `TCR`, `SCR`, `ISR`, `IER`, and `AK_IFR`.
- Bit masks define test-control behavior, status/control fields such as reset, powerdown, record enable, clock dividers, data format, LEDs, AKM status, and interrupt enable/status bits.
- Chip status flags are `PDAUDIOCF_STAT_IS_STALE`, `PDAUDIOCF_STAT_IS_CONFIGURED`, and `PDAUDIOCF_STAT_IS_SUSPENDED`.
- `struct snd_pdacf` stores ALSA card/index, I/O port, IRQ, register mutex and cache, AK4117 lock/device, chip status, PCM runtime state, data conversion flags, buffer accounting, and the owning `struct pcmcia_device`.
- `pdacf_reg_write()` caches and writes 16-bit I/O registers; `pdacf_reg_read()` reads 16-bit I/O registers.
- Prototypes expose creation, AK4117 setup, powerdown, optional PM, PCM creation, IRQ handlers, and reinitialization.

## Control Flow

The header itself has no standalone control flow. It supplies the register contract and state layout used by `pdaudiocf.c` during PCMCIA resource assignment and by companion files during hardware initialization, interrupt handling, PCM capture, and suspend/resume.

## Dependencies

The header depends on ALSA PCM types, Linux I/O and interrupt helpers, PCMCIA CIS/device types, and ALSA AK4117 support. Hardware dependencies are the PDAudioCF 16-bit I/O register map and AKM receiver/control semantics.

## Integration Points

It is included by the PDAudioCF source files to share one chip representation. The PCMCIA shell fills `p_dev`, `port`, `irq`, and configuration flags; core code uses register helpers and AK4117 state; PCM/IRQ code uses the PCM fields and status flags.

## Risks

Register cache indexing assumes register offsets are even and within the eight-entry `regmap`. Incorrect bit masks can leave the FPGA/AKM/SRAM in reset or powerdown, enable wrong data width, or miss interrupts. PCM state fields are shared with IRQ code, so updates require the right locking discipline. Stale/suspended/configured flags are critical to avoid I/O after card removal or during PM transitions.

## Test and Build Signals

Build signals include successful compilation of all PDAudioCF objects against the shared prototypes. Runtime signals include correct 16-bit register access through the configured I/O base, AK4117 creation, interrupt status handling through `ISR`/`IER`, PCM buffer accounting progressing under IRQ load, and safe behavior when stale or suspended flags are set.
