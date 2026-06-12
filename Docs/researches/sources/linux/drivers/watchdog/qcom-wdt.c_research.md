# Research: sources/linux/drivers/watchdog/qcom-wdt.c

## Purpose
This file implements watchdog-core support for Qualcomm KPSS/APCS/APSS watchdog blocks. It supports multiple register layouts, optional bark/pretimeout IRQs, bootstatus reporting, restart by forcing a short bite timeout, and suspend/resume.

## Important APIs/data structures
`enum wdt_reg` names logical watchdog registers. `struct qcom_wdt_match_data` supplies register offsets, pretimeout support, and maximum tick count. `struct qcom_wdt` embeds the watchdog, clock rate, MMIO base, and selected layout. `qcom_wdt_ops` implements start, stop, ping, set-timeout, set-pretimeout, and restart.

## Control flow
Probe selects match data, allocates state, retrieves resource 0, applies optional `cpu-offset`, maps the adjusted resource, enables the input clock, validates the clock rate against max tick count, optionally requests bark IRQ for pretimeout, initializes watchdog limits and layout, reads status for bootstatus, chooses a default timeout capped at 30 seconds, applies DT timeout, normalizes already-running hardware by restarting it and marking `WDOG_HW_RUNNING`, registers the watchdog, and stores platform data. Start disables the watchdog, resets it, writes bark and bite tick counts based on timeout/pretimeout, and enables. Ping writes reset. Timeout/pretimeout setters update fields and restart hardware. Restart programs bark and bite to 128 ms, enables, barriers, and delays.

## Dependencies
The driver depends on OF match data, platform MMIO resources, clock framework, optional IRQs, watchdog core, and Qualcomm device-tree properties such as `cpu-offset`.

## Integration points
It binds `qcom,apss-wdt-ipq5424`, `qcom,kpss-timer`, `qcom,scss-timer`, and `qcom,kpss-wdt`. Pretimeout notifications flow through `watchdog_notify_pretimeout()` when supported by match data and IRQ presence.

## Risks
Probe mutates the `struct resource` start/end fields when applying `cpu-offset`, which can affect later users of the same resource object. `bark = timeout - pretimeout` assumes watchdog core prevents invalid pretimeout values. Clock rates larger than max tick count are rejected because a one-second timeout would overflow hardware.

## Test/build signals
Build requires OF, clocks, IRQ support, platform bus, and watchdog core. Runtime tests should verify each layout's offsets, `cpu-offset` mapping, clock-rate validation, pretimeout IRQ path, bootstatus from status bit, already-running normalization, restart bite timing, and suspend/resume behavior.
