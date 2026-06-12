# Research: sources/linux/net/devlink/linecard.c

## Purpose
`linecard.c` implements devlink linecard objects: creation/destruction, supported type reporting, provisioning/unprovisioning requests, state transitions, activation/deactivation, netlink get/set/dump commands, notifications, and optional nested devlink attachment.

## Important APIs/Data Structures
`struct devlink_linecard` stores list linkage, owning devlink, linecard index, ops, private data, state, `state_lock`, current type, supported type array, type count, and nested relationship index. `struct devlink_linecard_type` stores a type string and driver-private type pointer.

Exported APIs include `devlink_linecard_index()`, `devl_linecard_create()`, `devl_linecard_destroy()`, `devlink_linecard_provision_set()`, `devlink_linecard_provision_clear()`, `devlink_linecard_provision_fail()`, `devlink_linecard_activate()`, `devlink_linecard_deactivate()`, and `devlink_linecard_nested_dl_set()`.

Netlink handlers include `devlink_nl_linecard_get_doit()`, `devlink_nl_linecard_get_dumpit()`, and `devlink_nl_linecard_set_doit()`.

## Control Flow
Creation validates required ops, rejects duplicate indexes, allocates and initializes a linecard in `UNPROVISIONED` state, initializes supported types from driver callbacks, links it into the devlink list, and emits a new notification. Get/dump paths lock `state_lock` and serialize index, state, current type, supported types, and nested devlink handle.

Set requests interpret a non-empty `DEVLINK_ATTR_LINECARD_TYPE` as provisioning and an empty string as unprovisioning. Provisioning rejects busy states, validates the requested type, allows idempotent same-provision requests when the driver supports that check, sets state to `PROVISIONING`, notifies, drops the state lock, and calls driver `provision()`. Unprovisioning similarly transitions to `UNPROVISIONING`, notifies, and calls driver `unprovision()`. Driver callbacks later confirm or fail provisioning through exported state transition helpers.

Nested devlink attachment uses the relationship helper from `core.c`; relationship notifications re-emit linecard state and cleanup clears the stored relationship index.

## Dependencies
The file depends on devlink internal netlink helpers, generic netlink, mutexes, list management, nested devlink relationship APIs, and driver-provided `struct devlink_linecard_ops`.

## Integration Points
Modular hardware drivers register linecards under a devlink instance and implement type enumeration plus provision/unprovision operations. Userspace manages linecard type selection through devlink netlink commands. Nested devlink support lets a provisioned linecard expose its own devlink instance while still appearing under the parent linecard.

## Risks
Linecard state transitions rely on both synchronous netlink paths and asynchronous driver callbacks; inconsistent callback ordering can leave stale type or state. The code intentionally drops `state_lock` while invoking driver provision/unprovision, so concurrent requests must be blocked by state checks. Destroy must not race with active nested relationships or asynchronous driver completion. This source copy contains a duplicated local `err` declaration in `devlink_linecard_type_set()`, which should be verified by build output.

## Test/Build Signals
Tests should cover duplicate linecard creation, type enumeration, get/dump multipart behavior, unsupported type rejection, idempotent same-provision, busy provisioning/unprovisioning rejection, provision failure recovery, activation/deactivation state warnings, nested devlink attach notifications, and build diagnostics for duplicate declarations.
