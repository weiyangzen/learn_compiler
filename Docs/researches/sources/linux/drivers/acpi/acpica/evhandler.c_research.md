# Research: sources/linux/drivers/acpi/acpica/evhandler.c

## Purpose
`evhandler.c` manages operation-region address-space handlers. It installs default handlers during subsystem init, checks whether defaults are already present, walks namespace branches to bind handlers to compatible regions, and implements the core `acpi_ev_install_space_handler()` path that creates handler objects and attaches them to devices or the root node.

## Important APIs And Data Structures
- Initialization entry point: `acpi_ev_install_region_handlers()`.
- Query helper: `acpi_ev_has_default_handler()`.
- Namespace walk callback: internal `acpi_ev_install_handler()`.
- Handler lookup: `acpi_ev_find_region_handler()`.
- Main installer: `acpi_ev_install_space_handler()`.
- Key data structures include device attached objects’ `common_notify.handler` linked list and `ACPI_TYPE_LOCAL_ADDRESS_HANDLER` objects with `space_id`, `handler`, `setup`, `context`, `context_mutex`, and `region_list`.
- `acpi_gbl_default_address_spaces[]` defines which spaces get automatic default handlers.

## Control Flow
`acpi_ev_install_region_handlers()` acquires the namespace mutex and installs default handlers for system memory, system I/O, PCI config, and data table spaces at the namespace root. It tolerates `AE_SAME_HANDLER` and `AE_ALREADY_EXISTS`, reflecting the fact that these defaults may already be installed by earlier code or platform-specific setup.

`acpi_ev_has_default_handler()` scans the handler linked list attached to a namespace node’s object and returns true when it finds a handler for the requested space with the `ACPI_ADDR_HANDLER_DEFAULT_INSTALLED` flag.

The namespace walk callback `acpi_ev_install_handler()` is used after a new handler object is created. For device nodes it checks whether a closer handler for the same space already exists; if so, it returns `AE_CTRL_DEPTH` so namespace walking skips that entire branch and preserves handler scoping rules. For region nodes, it ignores regions of other space IDs, detaches any previous handler, and attaches the new one.

`acpi_ev_install_space_handler()` is the main public path. It validates that the target node is a device, processor, thermal zone, or root. If `ACPI_DEFAULT_HANDLER` is requested, it maps the space ID to ACPICA’s built-in handler and setup routines and tags the handler as default-installed. It then ensures a device object exists on the target node, verifies no conflicting handler is already installed, allocates a handler object plus context mutex, links the handler into the target object’s handler list, and walks the namespace below the target to connect all matching regions. For non-default handlers, region setup and `_REG` execution are expected to happen immediately as part of region attachment.

## Dependencies
- Namespace object attachment and walking support.
- Region attachment/detachment logic from `evregion.c`.
- Default handler/setup implementations from interpreter and region-init files.
- Mutex primitives and namespace locking discipline.

## Integration Points
- Called during ACPICA init before operation-region access begins.
- Region accesses in `evregion.c` depend on the handler objects installed here.
- Device-scoped handlers installed by external ACPI APIs flow through the same function and therefore share the same scoping semantics as built-in defaults.

## Risks
- Handler scoping is the core semantic guarantee here; missing the `AE_CTRL_DEPTH` branch would let outer handlers override closer device-specific ones.
- Root-installed default handlers are a deliberate policy choice to keep certain spaces always available, especially for module-level AML execution.
- Default handler mapping is compile-option sensitive for PCI-related spaces; build configuration affects which spaces are accepted.
- The installer creates device objects on-demand when absent, so caller expectations about preexisting attached objects must remain aligned.

## Test/Build Signals
- Runtime signals include explicit logs for duplicate/conflicting handlers and region attachment activity.
- Good tests cover default-handler installation at root, device-local handler shadowing, reinstallation of the same handler, installation of conflicting handlers, and region rebinding after a new closer handler appears.
- `ACPI_PCI_CONFIGURED` changes accepted default spaces and should be part of config coverage.
