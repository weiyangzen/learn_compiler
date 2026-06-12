# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_aux.h

## Purpose
`dp_aux.h` declares the MSM DisplayPort AUX adapter API used by DP display, controller, panel, and link code.

## Important APIs/Data Structures
The header exposes AUX lifecycle functions (`msm_dp_aux_get()`, `msm_dp_aux_put()`, register/unregister, init/deinit), transfer gating (`msm_dp_aux_enable_xfers()`), reconfiguration (`msm_dp_aux_reconfig()`), ISR dispatch (`msm_dp_aux_isr()`), HPD control/status helpers, and link-connected query. The public object type is DRM's `struct drm_dp_aux`.

## Control Flow
Callers allocate a DRM AUX adapter, initialize/register it, enable transfers once an external sink is usable, route controller AUX interrupts to the ISR, and disable/unregister/deinit it during teardown or power transitions. HPD helpers enable the hardware detector and mask/unmask HPD interrupt bits.

## Dependencies
The header depends on DRM DP helper declarations and forward-declares `struct phy`. Implementation depends on DP register and PHY APIs.

## Integration Points
`dp_ctrl.c` uses the AUX object for DPCD link training and routes ISR bits to `msm_dp_aux_isr()`. DP display hotplug code uses HPD helpers and transfer gating. Panel probing and EDID reading use the `drm_dp_aux` interface.

## Risks
Callers must respect initialization and transfer-enable state to avoid unclocked or disconnected AUX access. HPD status helpers expose raw-ish register state and require the caller to mask/interpret returned bits correctly.

## Test/Build Signals
Compile signals include matching prototypes with `dp_aux.c` and users. Runtime signals include successful AUX registration, HPD enable/disable behavior, and stable ISR-driven transfer completion.
