# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/gk20a.c

## Purpose
This file provides the GK20A FIFO function table, largely reusing GK208/GK110/GK104 paths for Tegra-class Kepler FIFO support.

## Important APIs and Data Structures
The exported constructor is `gk20a_fifo_new()`. The local `nvkm_fifo_func gk20a_fifo` defines the reused helper set and exposed channel class.

## Control Flow
The constructor calls `nvkm_fifo_new_()` with the GK20A table. Shared FIFO lifecycle then uses NV50 channel counts, GK110 CHID/CGID construction, GK104 runlist construction/init/interrupts, GK208 runqueues, and GK110 channel behavior.

## Dependencies
It includes `priv.h` and NVIF class IDs and references helpers from GF100/GK104/GK110/GK208.

## Integration Points
This is the GK20A-specific constructor selected by platform device setup. It exposes `KEPLER_CHANNEL_GPFIFO_A` without a user-visible channel group class in the table.

## Risks
The file assumes GK20A hardware is compatible with the reused Kepler helper set. The channel group function is present but no group class is exposed, so callers rely on implicit/internal groups.

## Test and Build Signals
Signals include successful FIFO engine creation on GK20A, channel allocation, runlist scheduling, and PBDMA interrupt handling through reused helpers.
