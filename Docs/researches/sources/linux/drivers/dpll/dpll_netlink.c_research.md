# Research: sources/linux/drivers/dpll/dpll_netlink.c

## Purpose
This file is the main generic-netlink implementation for the Linux DPLL management framework. It translates internal `dpll_device` and `dpll_pin` state into user-visible netlink messages, parses `DEVICE_*` and `PIN_*` set requests, and emits multicast notifications when devices or pins are created, deleted, or changed.

## Important APIs/Data Structures
`struct dpll_dump_ctx` stores dump cursor state across multipart netlink dumps. The main exported entry points are `dpll_nl_device_id_get_doit()`, `dpll_nl_device_get_doit()`, `dpll_nl_device_get_dumpit()`, `dpll_nl_device_set_doit()`, `dpll_nl_pin_id_get_doit()`, `dpll_nl_pin_get_doit()`, `dpll_nl_pin_get_dumpit()`, and `dpll_nl_pin_set_doit()`. Notification helpers `dpll_device_create_ntf()`, `dpll_device_delete_ntf()`, `dpll_device_change_ntf()`, `dpll_pin_create_ntf()`, `dpll_pin_delete_ntf()`, and `dpll_pin_change_ntf()` wrap message assembly plus multicast.

## Control Flow
For GET requests, the pre-doit hooks lock `dpll_lock` and resolve `info->user_ptr[0]` to a target object by ID. The command handlers then build a reply skbuff, call `dpll_device_get_one()` or `dpll_cmd_pin_get_one()`, and reply through generic netlink. For SET requests, `dpll_set_from_nlattr()` and `dpll_pin_set_from_nlattr()` iterate attributes and dispatch to focused setters such as `dpll_mode_set()`, `dpll_phase_offset_monitor_set()`, `dpll_pin_freq_set()`, `dpll_pin_phase_adj_set()`, `dpll_pin_parent_device_set()`, `dpll_pin_parent_pin_set()`, `dpll_pin_esync_set()`, and `dpll_pin_ref_sync_set()`. Multi-parent pin updates use rollback logic when a per-DPLL operation fails after earlier references already changed.

## Dependencies
The file depends directly on `dpll_core.h` internals such as `dpll_device_xa`, `dpll_pin_xa`, `dpll_lock`, object lookup helpers, and property storage embedded in framework objects. It also depends on the generated family declaration and policies from `dpll_nl.h`, generic-netlink support from `<net/genetlink.h>`, and UAPI enums/attributes from `<uapi/linux/dpll.h>`.

## Integration Points
Drivers plug in through `struct dpll_device_ops` and `struct dpll_pin_ops`; this file never interprets hardware directly. Instead it calls driver callbacks like `mode_get/set`, `lock_status_get`, `phase_offset_monitor_get/set`, `freq_monitor_get/set`, `frequency_get/set`, `phase_adjust_get/set`, `prio_get/set`, `state_on_dpll_get/set`, `state_on_pin_get/set`, `esync_get/set`, `ref_sync_get/set`, `ffo_get`, and `measured_freq_get`. Netdev integration is exposed through `dpll_netdev_pin_handle_size()` and `dpll_netdev_add_pin_handle()`, which read `net_device->dpll_pin`.

## Risks
This file is policy-heavy and has many partial-update paths. The highest-risk behavior is the multi-reference rollback logic for pin frequency, eSync, reference-sync, and phase-adjust changes, because failures can leave users with a successful partial rollback but stale extack context. The code also assumes callback availability matches capability bits; a driver exposing inconsistent callbacks or properties would surface as `-EOPNOTSUPP`, WARNs, or malformed user experience. Message-size handling is careful but broad; any new attribute added to device or pin reporting must preserve nested attribute cancellation discipline.

## Test/Build Signals
Build correctness is tied to the generated family declarations in `dpll_nl.[ch]` and the UAPI attribute numbering. Runtime signals include successful `DEVICE_GET`/`PIN_GET` dumps, extack strings for validation failures, and multicast notifications on object changes. The file has no self-tests here, so validation is primarily by netlink command behavior and by framework-driver callback coverage.
