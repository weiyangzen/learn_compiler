# Research: sources/linux/drivers/acpi/acpica/evxfregn.c

## Purpose
`evxfregn.c` exposes public APIs for installing and removing address-space handlers on ACPI devices and for explicitly running `_REG` methods. It is the external coordination layer between namespace device objects, operation-region handler attachment, and `_REG` execution timing.

## Important APIs and data structures
- `acpi_install_address_space_handler()`
- `acpi_install_address_space_handler_no_reg()`
- `acpi_remove_address_space_handler()`
- `acpi_execute_reg_methods()`
- Internal helper: `acpi_install_address_space_handler_internal()`
- Key objects: `struct acpi_namespace_node`, handler lists rooted at `obj_desc->common_notify.handler`, per-handler `address_space.region_list`.

## Control flow
Handler installation funnels through `acpi_install_address_space_handler_internal()`. It validates the device handle, acquires `ACPI_MTX_NAMESPACE`, resolves the namespace node, then calls `acpi_ev_install_space_handler()` for the requested `space_id`. If `run_reg` is true, it immediately executes all matching `_REG` methods via `acpi_ev_execute_reg_methods(..., ACPI_REG_CONNECT)`.

The `no_reg` variant is identical except it defers `_REG` execution; the header comment explicitly recommends this path when the subsystem is not yet safe to execute `_REG`.

Removal acquires the namespace mutex, validates that the target is a device/processor/thermal/root node, obtains the attached object, then walks the linked list of address-space handlers. On a match, it validates that the supplied handler pointer matches the installed one, iterates `handler_obj->address_space.region_list`, and repeatedly calls `acpi_ev_detach_region(region_obj, TRUE)` until all associated regions are detached. Only then does it unlink the handler object from the handler list and drop its reference.

`acpi_execute_reg_methods()` is the explicit deferred path: validate handle, then call `acpi_ev_execute_reg_methods(node, max_depth, space_id, ACPI_REG_CONNECT)` under `ACPI_MTX_NAMESPACE`.

## Dependencies
- Namespace services from `acnamesp.h` for handle validation and attached-object lookup.
- Event-region core from `acevents.h` for handler install, detach, and `_REG` execution.
- ACPICA internal object layout for walking `common_notify.handler` and per-handler region lists.

## Integration points
- Operation-region creation in `excreate.c` produces region objects that later bind to handlers installed here.
- Region I/O in `exconfig.c` and `exfldio.c` eventually routes through handler state established by these APIs.
- ACPICA subsystem initialization often installs default handlers first, then uses these entry points for host or driver-specific handlers.

## Risks
- `_REG` timing is explicitly sensitive; running it too early can execute AML before default handlers or hardware initialization are ready.
- Removal has to detach every bound region before destroying the handler object, otherwise stale region-to-handler links would remain.
- Handler matching uses both `space_id` and function pointer; supplying the wrong function pointer returns `AE_BAD_PARAMETER` even if the space exists.

## Test/build signals
- The file is always compiled, unlike the reduced-hardware-gated event files.
- Strong signals include successful install/remove on valid device-like nodes, correct rejection on unsupported node types, and visible `_REG` connect execution when `run_reg` or `acpi_execute_reg_methods()` is used.
