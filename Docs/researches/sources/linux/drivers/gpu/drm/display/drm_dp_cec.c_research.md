# Research: sources/linux/drivers/gpu/drm/display/drm_dp_cec.c

## Purpose

This file implements HDMI CEC tunneling over DisplayPort AUX for DP-to-HDMI and USB-C-to-HDMI adapters that expose the DP CEC DPCD registers. It manages a CEC adapter, routes transmit/receive operations through AUX, and handles CEC interrupts reported via DP service IRQs.

## Important APIs/Data Structures

Public functions are `drm_dp_cec_irq()`, `drm_dp_cec_attach()`, `drm_dp_cec_set_edid()`, `drm_dp_cec_unset_edid()`, `drm_dp_cec_register_connector()`, and `drm_dp_cec_unregister_connector()`. The implementation uses the `aux->cec` substructure, including its adapter pointer, connector pointer, lock, and delayed unregister work.

The `cec_adap_ops` table implements `adap_enable`, `adap_log_addr`, `adap_transmit`, `adap_monitor_all_enable`, and `adap_status`. Relevant DPCD registers include `DP_CEC_TUNNELING_CONTROL`, `DP_CEC_LOGICAL_ADDRESS_MASK`, transmit and receive message buffers, IRQ flags, capability, and `DP_DEVICE_SERVICE_IRQ_VECTOR_ESI1`.

## Control Flow

Connector registration stores the connector and initializes delayed unregister work. Attach cancels pending unregister, checks CEC tunneling capability, calculates CEC adapter capabilities and logical-address capacity, reuses an unchanged adapter or unregisters and recreates it, fills connector info, registers the CEC adapter, and sets the physical address.

IRQ handling checks that the AUX channel is valid, reads the DP service IRQ vector, handles CEC IRQ flags by receiving messages or completing transmit attempts, then clears the DP CEC IRQ bit. EDID unset invalidates the physical address and either keeps the adapter, unregisters immediately, or schedules delayed unregister depending on DPCD capability and the `drm_dp_cec_unregister_delay` parameter.

## Dependencies

The file depends on DRM DP helper DPCD access, DRM connector and EDID helpers, Linux delayed work, and the media CEC core. It is compiled when `CONFIG_DRM_DISPLAY_DP_AUX_CEC` is enabled and the display helper Kconfig selects CEC support.

## Integration Points

DP connector drivers register an AUX/connector pair and call attach or EDID helper functions as EDID appears or disappears. IRQ handlers call `drm_dp_cec_irq()` while handling IRQ_HPD. The media CEC core exposes the resulting `/dev/cecX` adapter to userspace.

## Risks

Many adapters advertise CEC tunneling even when the physical CEC pin is not wired, producing isolated CEC devices. MST hubs are not supported. HPD glitches can churn adapter registration if delay policy is wrong. AUX transfer failures must not leave stale CEC state, and adapter capability changes require full unregister/recreate.

## Test/Build Signals

Build signals require DP AUX CEC and CEC core support. Runtime signals include `/dev/cecX` creation for capable adapters, valid connector info and physical address from EDID, successful transmit completion on DPCD IRQ flags, received CEC messages reaching the CEC core, and delayed unregister behavior matching the module parameter.
