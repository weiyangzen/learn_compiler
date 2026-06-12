# Research: sources/linux/sound/pcmcia/pdaudiocf/pdaudiocf_core.c

## Purpose
This file provides the core PDAudioCF card support around FPGA reset, AK4117 receiver access, ALSA proc exposure, card private allocation, LED/status handling, and suspend/resume power sequencing. It is not the PCMCIA binding itself; it prepares the shared `struct snd_pdacf` state used by the PCM and IRQ files.

## Important APIs/Data Structures
- `snd_pdacf_create()` allocates `struct snd_pdacf`, initializes `reg_lock` and `ak4117_lock`, stores the chip in `card->private_data`, and creates the read-only proc entry.
- `snd_pdacf_ak4117_create()` resets the FPGA, creates the AK4117 instance with PDAudioCF register callbacks, configures AK4117 and FPGA format/IRQ/LED bits, and installs a change callback.
- `pdacf_reinit()`, `snd_pdacf_powerdown()`, `snd_pdacf_suspend()`, and `snd_pdacf_resume()` manage hardware reset and register restoration.
- `pdacf_ak4117_read()` and `pdacf_ak4117_write()` serialize AK4117 interface access with `ak4117_lock` and the `PDAUDIOCF_AK_SBP` busy bit.

## Control Flow
Creation starts with `snd_pdacf_create()`, then higher-level setup calls `snd_pdacf_ak4117_create()` after I/O resources exist. AK4117 access waits for the FPGA interface to become idle, performs the register transaction through `PDAUDIOCF_REG_AK_IFR`, and times out with device errors on stuck hardware. Rate-lock changes call `snd_pdacf_ak4117_change()`, which toggles `PDAUDIOCF_BLUE_LED_OFF` under `reg_lock`. Powerdown saves `SCR`, disables interrupt bits with direct port I/O, and resets with powerdown asserted. Resume reinitializes the FPGA, restores saved `SCR`, rebuilds AK4117 state, restores cached `TCR` and `IER`, waits briefly for PLL lock, then moves ALSA power state back to D0.

## Dependencies
The file depends on the PDAudioCF register definitions and `struct snd_pdacf` from `pdaudiocf.h`, ALSA core/proc helpers, AK4117 helpers, Linux delay/spinlock/mutex primitives, and raw PCMCIA I/O port access. It assumes register write helpers maintain `chip->regmap` except where comments intentionally use direct `inw/outw`.

## Integration Points
The PCM file uses `pdacf_reinit()` when capture closes, while the IRQ file relies on the AK4117 created here for rate/error checks. The PCMCIA probe path is expected to call these creation routines after assigning card resources. ALSA user space sees the proc node named `pdaudiocf` and AK4117 IEC958 controls built later by the PCM path.

## Risks
Busy-wait loops use fixed retry counts and can fail silently after logging, so hardware timing regressions may surface as missing AK4117 data. Direct `outw()` writes during suspend/powerdown intentionally bypass `regmap`, which is correct for preserving cached state but risky if future code assumes all hardware writes update the cache. LED state is tied to AK4117 unlock bits, so callback ordering matters during resume.

## Test/Build Signals
Build coverage requires `CONFIG_SND_PDAUDIOCF` and AK4117 support from ALSA. Runtime signals include successful card creation, `/proc/asound/.../pdaudiocf` reporting FPGA revision, no AK4117 timeout logs, correct IEC958 lock indication, and clean suspend/resume without stale IRQ handling.
