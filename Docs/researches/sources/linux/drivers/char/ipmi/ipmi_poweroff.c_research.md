# Research: sources/linux/drivers/char/ipmi/ipmi_poweroff.c

## Purpose
This file hooks the kernel power-off path into IPMI chassis or platform-specific shutdown commands. It discovers a usable IPMI interface, identifies the platform’s preferred shutdown mechanism, and replaces `pm_power_off` so final shutdown can be sent through IPMI even when interrupts are unavailable.

## Important APIs and Data Structures
- Global selection state: `ready`, `ipmi_user`, `ipmi_ifnum`, `specific_poweroff_func`, and `old_poweroff_func`.
- Static emergency message buffers `halt_smi_msg` and `halt_recv_msg`: avoid dynamic allocation in late shutdown/run-to-completion mode.
- `ipmi_request_wait_for_response()` and `ipmi_request_in_rc_mode()`: synchronous request helpers used for probing and final poweroff transactions.
- Detection/poweroff pairs:
  - `ipmi_atca_detect()` / `ipmi_poweroff_atca()`
  - `ipmi_cpi1_detect()` / `ipmi_poweroff_cpi1()`
  - `ipmi_dell_chassis_detect()`, `ipmi_hp_chassis_detect()`, `ipmi_chassis_detect()` / `ipmi_poweroff_chassis()`
- `struct poweroff_function poweroff_functions[]`: ordered platform policy table.
- `struct ipmi_smi_watcher smi_watcher`: learns when an IPMI interface appears or disappears.

## Control Flow
- Module init optionally registers a proc/sysctl knob for `poweroff_powercycle`, then registers `smi_watcher`.
- When a new SMI appears, `ipmi_po_new_smi()` filters by `ifnum_to_use`, creates an IPMI user, issues `GET_DEVICE_ID`, caches manufacturer/product/version/capability fields, and scans the ordered `poweroff_functions` table until one detector matches.
- On success it stores the chosen backend, saves the previous `pm_power_off`, replaces it with `ipmi_poweroff_function()`, and marks the module ready.
- `ipmi_poweroff_function()` is called during system shutdown and simply invokes the selected backend using run-to-completion request helpers so shutdown can proceed without interrupts.
- `ipmi_poweroff_atca()` sends PICMG power commands and may invoke an OEM Pigeon Point graceful restart hook detected during ATCA probing.
- `ipmi_poweroff_cpi1()` performs a longer OEM sequence: discover slot address, fetch active event receiver, request hotswap control, assert reset, and finally power down.
- `ipmi_poweroff_chassis()` issues the standard chassis control command, optionally attempting power cycle first and falling back to power down if the cycle request fails.
- If the chosen SMI disappears, `ipmi_po_smi_gone()` tears down the user and restores the previous `pm_power_off`.

## Dependencies
- IPMI user/request APIs from `<linux/ipmi.h>` and `<linux/ipmi_smi.h>`.
- Kernel shutdown integration via `pm_power_off`.
- Optional proc/sysctl support when `CONFIG_PROC_FS` is enabled.
- IPMI watcher registration from the message handler core.

## Integration Points
- Consumes interface discovery from `ipmi_msghandler.c` through `ipmi_smi_watcher_register()`.
- Uses synchronous request APIs and polling support supplied by the core and the chosen transport.
- Alters the global system poweroff function, so it sits directly on the kernel reboot/shutdown path.

## Risks
- The whole module is effectively single-interface and first-match oriented; if multiple BMCs exist, interface selection errors can redirect shutdown commands to the wrong controller.
- Detection logic uses vendor/product heuristics and capability bits, including explicit workarounds for Dell and HP systems that underreport chassis support; these heuristics can age poorly.
- Final shutdown requests intentionally ignore some completion anomalies such as `IPMI_UNKNOWN_ERR_COMPLETION_CODE`, trading observability for shutdown robustness.
- Replacing `pm_power_off` is globally invasive. If another module also expects to own poweroff, ordering and restore logic become important.

## Test/Build Signals
- Build signals: module parameters `ifnum_to_use` and `poweroff_powercycle`, optional proc/sysctl registration, and explicit `module_init`/optional `module_exit`.
- Runtime signals include probe logs for selected poweroff style, errors when `GET_DEVICE_ID` is too short or requests fail, and chassis power-cycle fallback messages.
- Good tests would simulate SMI arrival/removal, vendor-detection branches, run-to-completion request completion, and restoration of `pm_power_off` during cleanup or interface loss.
