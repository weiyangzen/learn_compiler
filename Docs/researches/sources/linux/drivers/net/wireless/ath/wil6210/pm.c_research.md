# Research: sources/linux/drivers/net/wireless/ath/wil6210/pm.c

## Purpose

`pm.c` implements wil6210 power-management policy and runtime PM wrappers. It decides whether the device can suspend, performs suspend/resume with radio kept on or powered off, coordinates network queues, and exposes runtime PM get/put/allow/forbid helpers.

## Important APIs and Data Structures

- `wil_can_suspend()` validates runtime or system suspend eligibility.
- `wil_suspend()` and `wil_resume()` dispatch to keep-radio-on or radio-off paths.
- `wil_pm_runtime_allow()`, `wil_pm_runtime_forbid()`, `wil_pm_runtime_get()`, and `wil_pm_runtime_put()` wrap runtime PM core calls.
- Internal helpers stop/wake connected net queues and handle WMI suspend/resume, IRQ/NAPI state, and full down/up transitions.
- `WIL6210_AUTOSUSPEND_DELAY_MS` defines autosuspend timing.

## Control Flow

Suspend starts by checking driver status, active scans, recovery/reset state, and interface conditions. If radio stays on, queues are stopped, a WMI suspend command is sent, the code waits for firmware response, and status bits are updated without full hardware teardown. If radio turns off, the driver performs a down/reset style path and marks suspended. Resume either sends a WMI resume and wakes queues for radio-on suspend, or reloads/reenables the device for radio-off suspend. Runtime PM wrappers keep register/WMI access paths from touching suspended hardware.

## Dependencies

The file depends on Linux PM runtime, netdevice queue helpers, wait queues/completions, WMI suspend/resume commands, core up/down/reset functions from `main.c`, interface activity checks from `netdev.c`, and status fields in `wil6210_priv`.

## Integration Points

`pcie_bus.c` calls `wil_can_suspend()`, `wil_suspend()`, and `wil_resume()` from PCI PM callbacks and PM notifier paths. `ethtool.c`, `netdev.c`, and other register/WMI users use runtime PM get/put wrappers. Debugfs exposes suspend statistics that are updated around these paths.

## Risks

Suspend is state-sensitive: active scans, firmware recovery, reset, WMI transactions, and connected queues can block or complicate the transition. Keep-radio-on mode depends on firmware suspend responses and platform PCIe-master control; radio-off mode depends on full reinitialization. Incorrect runtime PM reference handling can leave the device suspended during register access or prevent autosuspend indefinitely.

## Test and Build Signals

Build signals include PM runtime APIs and WMI suspend command declarations. Runtime tests should cover runtime idle/suspend/resume, system suspend with no interfaces, system suspend with connected interfaces and keep-radio-on enabled, scan-in-progress rejection, failed firmware suspend response accounting, queue stop/wake behavior, and repeated PM cycles without leaked references.
