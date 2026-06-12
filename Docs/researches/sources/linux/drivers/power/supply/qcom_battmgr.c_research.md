# Research: sources/linux/drivers/power/supply/qcom_battmgr.c

## Purpose
This file implements the Qualcomm PMIC GLINK battery manager power_supply driver. It communicates with battery-manager firmware over PMIC GLINK, registers battery/USB/wireless and sometimes AC supplies, supports multiple SoC firmware variants, handles property notifications, and exposes charge-control thresholds on variants that support them.

## Important APIs/Data Structures
`struct qcom_battmgr` is the main state object: device, PMIC GLINK client, variant, registered power supplies, unit type, request completion/error, service state, cached battery info/status, cached AC/USB/wireless state, enable work, and a mutex serializing firmware requests. Wire messages are represented by request structs such as `qcom_battmgr_property_request`, `qcom_battmgr_update_request`, charge/discharge time requests, charge-control requests, and the union-style `qcom_battmgr_message` response.

Variant descriptors and property arrays define the exposed supplies for SC8280XP, X1E80100, SM8350, and SM8550. SM8350-style firmware uses property-get opcodes and property maps, while SC8280XP/X1E80100-style firmware uses broader info/status/time requests.

## Control Flow
Probe allocates state, prepares power_supply configs, initializes work/mutex/completion, selects the variant from the parent compatible string with SM8350 fallback, loads optional charge-control thresholds from NVMEM cells, registers the variant-appropriate battery and source supplies, allocates a PMIC GLINK client, and registers it.

Property reads first require `service_up`. Battery reads update cached state through either the SC8280XP-style request sequence or the SM8350-style property request, then return cached values with unit checks for mAh versus mWh capacity properties. USB and wireless reads use the same variant split. AC is present only for SC8280XP/X1E80100-style variants. Threshold writes clamp requested start/end values, send the charge-control request, and update cached thresholds on success.

PMIC GLINK request flow sends a message, waits up to one second for the callback to complete the request, and returns the cached firmware result. The top-level callback dispatches notifications separately, then routes responses to SC8280XP or SM8350 parsers. Notifications invalidate info when needed and call `power_supply_changed()` on the affected supply. PDR service-up notifications set `service_up` and queue notification-enable work; service-down clears `service_up`.

## Dependencies
The driver depends on the auxiliary bus device `pmic_glink.power-supply`, PMIC GLINK client APIs, Qualcomm PDR service state notifications, OF matching on the parent PMIC GLINK device, NVMEM cells for stored charge limits, the power_supply class, mutexes, completions, and unit/math helpers.

## Integration Points
It exposes standard power_supply devices named `qcom-battmgr-bat`, `qcom-battmgr-usb`, `qcom-battmgr-wls`, and on some variants `qcom-battmgr-ac`. Source supplies use `supplied_to = "battery"` so the power_supply supplier graph can connect them to the battery. Firmware notifications are converted to power_supply change events and sysfs/uevent updates.

## Risks
The firmware cannot tolerate concurrent requests, so every request path must use `battmgr->lock`; missing serialization would cause timeouts or stale responses. Property maps are sparse arrays indexed by power_supply enum values, so unsupported enum values can map to zero if not rejected by the descriptor property list. The request path has a one-second timeout and service-down windows return `-EAGAIN`, so userspace must handle transient failures. Variant message formats differ substantially, making payload length checks and unit conversion critical. Charge threshold setters currently return success even if the underlying request fails, because they return `0` after the conditional cache update.

## Test/Build Signals
Build with auxiliary bus, PMIC GLINK, PDR, NVMEM, OF, and power_supply support. Runtime signals include variant selection from parent compatible, registration of the expected supply set, service-up enabling notifications, successful GLINK request/response completion, power_supply changes on battery/USB/wireless notifications, correct mAh/mWh capacity exposure per firmware unit, charge-control thresholds initialized from NVMEM and writable on supported variants, and clean `-EAGAIN` behavior while the firmware service is down.
