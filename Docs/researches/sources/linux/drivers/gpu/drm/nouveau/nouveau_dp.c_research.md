# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_dp.c

## Purpose
Implements DisplayPort sink probing, DPCD/LTTPR capability handling, MST detection, link training, link health checks, HPD IRQ service, power-down, and DP mode validation.

## Important APIs/Data Structures
Exports `nouveau_dp_detect`, `nouveau_dp_power_down`, `nouveau_dp_train`, `nouveau_dp_link_check`, `nouveau_dp_irq`, and `nv50_dp_mode_valid`. It operates on `struct nouveau_connector`, `struct nouveau_encoder`, DP AUX, encoder DP state arrays for rates/lanes/DPCD/downstream ports, and optional `struct nv50_mstm`.

## Control Flow
Detection powers AUX, handles cached eDP status, checks HPD, reads DPCD and optional LTTPR caps, builds a supported rate list, programs nvif output rates, reads sink descriptor/downstream info, and decides NONE/SST/MST. Link training chooses lane count and rate combinations sufficient for the requested mode or MST minimum, asks nvif output firmware to train, and performs a post-link-training adjustment loop when required. HPD IRQ work services MST or CEC/sink-count changes and then queues connector HPD handling.

## Dependencies
Depends on DRM DP helpers, Nouveau connector/encoder/CRTC state, nvif output DP AUX/rates/train/drive methods, MST manager helpers, and module parameter `mst`.

## Integration Points
Connector detection calls `nouveau_dp_detect`; connector IRQ work calls `nouveau_dp_irq`; mode validation for DP outputs calls `nv50_dp_mode_valid`; encoder modeset paths call link training and power-down.

## Risks
DP behavior is sensitive to AUX power state, runtime PM, LTTPR detection, sink count quirks, and MST suspended state. Link training must serialize with `hpd_irq_lock`. Mode validation currently notes it does not validate GPU-advertised DP caps.

## Test/Build Signals
Runtime coverage should include eDP cached detection, SST monitor hotplug, MST hub plug/unplug, sink-count dongles, LTTPR displays, retraining after HPD IRQ, high-bandwidth mode rejection, and `mst=0/1` module parameter behavior.
