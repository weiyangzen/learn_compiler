# Research: sources/linux/drivers/soc/qcom/pdr_interface.c

## Purpose
This file implements Qualcomm Protection Domain Restart helper logic on top of QMI service registry locator and notifier services. It lets clients discover protection-domain service instances, receive up/down state callbacks, acknowledge state indications, and request PD restarts.

## Important APIs/data structures
Exported APIs are `pdr_handle_alloc()`, `pdr_handle_release()`, `pdr_add_lookup()`, and `pdr_restart_pd()`. `struct pdr_handle` owns locator and notifier `qmi_handle`s, lookup and indication-ack lists, locks, work items, workqueues, and the client status callback. `struct pdr_service` stores service name/path, QRTR address, service/instance IDs, state, lookup/register/remove flags, and list node. `struct pdr_list_node` queues state indications until the client callback has run and the QMI ack can be sent.

## Control flow
`pdr_handle_alloc()` initializes locks/lists/work, creates notifier and indack workqueues, initializes the locator QMI handle, looks up `QMI_SERVICE_ID_SERVREG_LOC`, then initializes the notifier handle with the state indication handler. `pdr_add_lookup()` validates service strings, rejects duplicate service paths, queues a lookup item, and schedules locator work.

When the locator service appears, `pdr_locator_new_server()` stores its QRTR address and schedules `pdr_locator_work()`. Locator work calls `pdr_locate_service()`, which pages through domain-list responses until it finds the requested service path, then registers a QMI lookup for that notifier instance. When the notifier server appears, notifier work registers a listener and invokes the client state callback. State indications are decoded by `pdr_indication_cb()`, queued to `indack_wq`, delivered to the client under `status_lock`, and then acknowledged with `SERVREG_SET_ACK_REQ`.

`pdr_restart_pd()` checks that the service is still tracked and connected, sends `SERVREG_RESTART_PD_REQ`, and maps disabled restart to `-EOPNOTSUPP` and other QMI failures to `-EREMOTEIO`.

## Dependencies
The file depends on the internal service-registry message structs and QMI elem-info arrays from `pdr_internal.h`, public PDR constants from `<linux/soc/qcom/pdr.h>`, QRTR/QMI handles, workqueues, mutexes, and Linux list management.

## Integration points
PMIC GLINK and other Qualcomm subsystem drivers can allocate a PDR handle and add lookups for service paths. QMI message IDs and payload lengths must match the service registry definitions. The callback contract is state, service path, and caller private data, serialized by `status_lock`.

## Risks
List locking is central: lookup lists are traversed from QMI callbacks and workqueue contexts. `pdr_indack_work()` iterates `indack_list` without holding `list_lock` for the entire traversal, so correctness relies on the ordered workqueue and current producers appending under lock. `pdr_notify_lookup_failure()` deletes and frees non-`-ENXIO` failures while locator work is iterating. Locator service disappearance clears address state but pending lookups stay queued. Clients must not use a freed `pdr_service` after handle release.

## Test/build signals
Build coverage should include QMI helpers and the generated service-registry elem-info definitions. Runtime signals include locator lookup success, notifier server discovery, register-listener success, ordered state callbacks, successful indication ack sends, and expected errors for missing services or disabled restart requests.
