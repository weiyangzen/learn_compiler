# Research: sources/linux/sound/soc/img/img-spdif-in.c

## Purpose
This file implements an IMG SPDIF input controller as an ASoC stereo capture DAI using dmaengine PCM. It includes lock acquisition controls, IEC958 status reporting, and single- or multi-frequency clock generator programming.

## Important APIs/Data Structures
`struct img_spdif_in` stores MMIO base, sys clock, DMA data, lock state, tracking parameters, frequency configuration, active flag, suspend snapshots, and cached write-only ACLKGEN registers. The DAI adds PCM controls for IEC958 status, multi-frequency acquire, lock frequency, TRK, and lock thresholds.

## Control Flow
Probe maps MMIO, gets the `sys` clock, enables runtime PM, resets hardware, initializes spinlock and default lock thresholds, writes the control register, registers component and dmaengine PCM. `hw_params` accepts only stereo S32_LE and programs a single-rate clock generator. The multi-frequency control can preprogram four acquisition rates while inactive. Trigger start sets sample-rate-detect behavior and starts capture; trigger stop clears it and marks the device inactive.

## Dependencies
The driver depends on MMIO, optional reset, runtime PM, a sufficiently fast `sys` clock, dmaengine PCM, ASoC kcontrols, spinlocks, and compatible `img,spdif-in`.

## Integration Points
The capture DAI exposes IEC958 controls to userspace. DMA reads the RX FIFO with 32-bit width and maxburst 4. Machine drivers provide the card-level connection, while userspace can tune lock and frequency acquisition before streaming.

## Risks
Clock generator programming is rejected while active; user controls return `-EBUSY` during capture. `img_spdif_in_get_lock_freq()` indexes `multi_freqs` from a hardware status field, so invalid hardware values could produce bad indexing if not constrained by hardware. The system clock must satisfy the 24x bit-rate minimum.

## Test/Build Signals
Build is controlled by `CONFIG_SND_SOC_IMG_SPDIF_IN`. Runtime validation should test IEC958 status reads, lock threshold controls, single and multi-frequency capture setup, suspend/resume restoration of write-only ACLKGEN state, and rejection of non-stereo or non-S32 formats.
