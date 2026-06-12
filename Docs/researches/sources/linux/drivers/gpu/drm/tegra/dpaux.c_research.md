# Research: sources/linux/drivers/gpu/drm/tegra/dpaux.c

## Purpose

`dpaux.c` implements the Tegra DisplayPort AUX controller platform driver. It provides the DRM DP AUX transfer callback, HPD interrupt handling, AUX/I2C pad muxing, runtime PM, optional pinctrl integration, AUX bus population, and attachment helpers used by Tegra display outputs.

## Important APIs and Data Structures

- `struct tegra_dpaux` wraps `struct drm_dp_aux`, device resources, SoC pad drive settings, MMIO base, IRQ, attached `tegra_output`, reset/clock/regulator resources, transfer completion, hotplug work, and optional pinctrl descriptors.
- `struct tegra_dpaux_soc` stores per-SoC AUX pad drive parameters: `cmh`, `drvz`, and `drvi`.
- Public helpers declared in `drm.h`: `drm_dp_aux_find_by_of_node()`, `drm_dp_aux_attach()`, `drm_dp_aux_detach()`, `drm_dp_aux_detect()`, `drm_dp_aux_enable()`, and `drm_dp_aux_disable()`.
- `tegra_dpaux_transfer()` is assigned to `dpaux->aux.transfer` and is the core DRM AUX transaction implementation.
- Pinctrl functions expose a `dpaux-io` group with `aux`, `i2c`, and `off` mux functions when `CONFIG_GENERIC_PINCONF` is enabled.

## Control Flow

Probe allocates the controller, maps registers, gets IRQ, reset, module and parent clocks, sets the parent clock to 270 MHz, gets optional VDD, enables runtime PM, requests and disables IRQ, initializes `drm_dp_aux`, configures pads in I2C mode for HDMI/DDC default use, registers optional pinctrl, enables and clears AUX interrupts, adds the controller to the global `dpaux_list`, and populates DP AUX endpoint devices.

The AUX transfer path validates the 16-byte FIFO limit, encodes I2C/AUX request type and MOT/address-only behavior, writes the address/control registers, writes outbound FIFO for writes, starts the transaction, waits for IRQ completion, clears error status, maps hardware reply type to DRM AUX replies, reads inbound FIFO for complete I2C reads, and returns either byte count or negative error.

Interrupt handling clears pending interrupt bits, schedules hotplug work for plug/unplug events, completes transfers on AUX done, and leaves IRQ pulse events as TODO. Attach registers the AUX channel with a DRM device, marks the connector as HPD-polled, stores the output pointer, optionally enables VDD and waits for panel HPD connected, then enables IRQ. Detach unregisters AUX, disables IRQ, optionally disables VDD and waits for panel disconnect, and clears output state for panel outputs. Runtime PM asserts/deasserts reset and gates clocks.

## Dependencies

This file depends on Linux clock, reset, interrupt, regulator, pinctrl, workqueue, PM runtime, platform, and MMIO APIs. DRM dependencies are DP helper, DP AUX bus population, panel, and connector helpers. Local dependencies are `dp.h`, `dpaux.h`, `drm.h`, and `trace.h`.

## Integration Points

- Registered as `tegra_dpaux_driver`, matched by Tegra124/Tegra210/Tegra186/Tegra194 DPAUX compatibles.
- `drm_dp_aux_find_by_of_node()` lets output drivers locate the AUX controller from device tree.
- `drm_dp_aux_attach()` and `drm_dp_aux_detach()` connect the AUX controller to a `tegra_output` connector lifecycle.
- `drm_dp_aux_enable()` switches pads to AUX mode for DP; default probe state uses I2C mode for HDMI-style DDC use.
- Hotplug work notifies the DRM connector device through `drm_helper_hpd_irq_event()`.

## Risks

- AUX reads check `msg->reply` instead of the locally decoded `reply` before reading FIFO, so the condition depends on the incoming message state rather than the just-read hardware reply.
- `drm_dp_aux_attach()` can return after enabling panel VDD without unregistering AUX or disabling VDD if HPD wait times out.
- `drm_dp_aux_detach()` unregisters AUX and disables IRQ before regulator disable and HPD wait; failure leaves partially detached state.
- The global `dpaux_list` is protected by a mutex for lookup/list updates, but returned AUX pointers are not refcounted by this helper.
- IRQ event handling for `DPAUX_INTR_IRQ_EVENT` is a TODO, so DP sink IRQ pulse semantics may be incomplete.

## Test and Build Signals

Build coverage requires `CONFIG_DRM_TEGRA` and optional `CONFIG_GENERIC_PINCONF`. Runtime signals include probe logs for missing resources, IRQ request failures, AUX transfer `-ETIMEDOUT`, `-EIO`, or `-EBUSY`, HPD connector changes, AUX bus endpoint population errors, pinctrl registration errors, and successful DP/eDP DPCD reads through `dp.c`.
