# Research: sources/linux/drivers/acpi/acpica/evregion.c

## Purpose
`evregion.c` is the central operation-region runtime layer. It initializes `_REG` state for default spaces, dispatches reads and writes to installed address-space handlers, attaches and detaches regions from handlers, executes `_REG` connect/disconnect methods, and runs namespace walks that synchronize handler availability with region usability.

## Important APIs And Data Structures
- Initialization: `acpi_ev_initialize_op_regions()`.
- Region access: `acpi_ev_address_space_dispatch()`.
- Binding management: `acpi_ev_attach_region()` and `acpi_ev_detach_region()`.
- `_REG` execution helpers: `acpi_ev_execute_reg_method()` and `acpi_ev_execute_reg_methods()`.
- Namespace walk callback: internal `acpi_ev_reg_run()`.
- Orphan `_REG` support: internal `acpi_ev_execute_orphan_reg_method()`.
- Core runtime objects are region operand objects, secondary extra objects holding `region_context` and cached `_REG` method nodes, and address-handler objects with handler/setup/context fields.

## Control Flow
`acpi_ev_initialize_op_regions()` runs after default handlers are installed. With the namespace mutex held, it checks each default address space at the root; when the default handler is present, it runs `_REG(..., CONNECT)` walks for that space so firmware sees those regions become available.

`acpi_ev_address_space_dispatch()` is the hot path for field/region accesses. It locates the region’s secondary object and attached handler, refuses access when no handler or no setup routine exists, and lazily performs one-time region setup when `AOPOBJ_SETUP_COMPLETE` is absent. Setup may require temporarily leaving the interpreter because it can trigger control methods such as `_REG`. After setup, the function computes the physical/logical address and invokes the address-space handler. For non-default handlers it leaves the interpreter around the call because arbitrary handler code may block. Special handling exists for PCC, FFH, GenericSerialBus, and GPIO so per-access connection metadata is marshaled through the shared handler context under a mutex.

Region binding is managed through linked lists. `acpi_ev_attach_region()` links a region onto the front of a handler’s `region_list`, stores the handler pointer into the region, and adds a handler reference. `acpi_ev_detach_region()` unlinks the region, executes `_REG(..., DISCONNECT)`, calls the setup routine with `ACPI_REGION_DEACTIVATE` if setup had completed, clears the region’s handler pointer, and drops the handler reference.

`acpi_ev_execute_reg_method()` looks up a `_REG` method in the parent scope of the region, caches it in the secondary object, and executes it with arguments `(space_id, connect/disconnect)` when the connect-state bit indicates a transition is actually needed. `acpi_ev_execute_reg_methods()` performs a namespace walk for all regions of a given space and then handles EC/GPIO orphan `_REG` methods that exist without matching region objects. `acpi_ev_reg_run()` is the callback that filters for matching `ACPI_TYPE_REGION` objects and calls `acpi_ev_execute_reg_method()`.

## Dependencies
- Namespace search, walk, handle, and evaluate services.
- Address-space handler installation/lookup from `evhandler.c`.
- Interpreter lock management for transitions out of the AML interpreter.
- Setup routines for default and specialized region spaces from `evrgnini.c` and interpreter handler implementations.

## Integration Points
- Every operation-region read/write eventually flows through `acpi_ev_address_space_dispatch()`.
- Handler installation in `evhandler.c` uses `acpi_ev_attach_region()` and causes `_REG` execution through this file.
- Region initialization in `evrgnini.c` and `dswload2.c` converges here once a handler is found.
- GSBUS/GPIO/PCC/FFH access semantics rely on the per-access context preparation in this file.

## Risks
- Leaving and re-entering the interpreter around setup and non-default handlers is mandatory; mistakes here produce deadlocks or illegal reentrancy.
- Shared handler context for GSBUS/GPIO is mutex-protected only during the call; any future context expansion has to preserve that synchronization model.
- `_REG` execution state is cached but refreshed when looked up again, reflecting dynamic namespace changes; stale caching would break `Load()` scenarios.
- Detach order matters: unlinking, `_REG(DISCONNECT)`, deactivation, and reference dropping must remain balanced or region accesses may race a half-detached handler.

## Test/Build Signals
- Strong diagnostics exist for missing handlers, missing setup routines, handler-return failures, and `_REG` execution problems.
- Regression cases should include default and non-default handlers, lazy setup, EC timeout reporting, GSBUS/GPIO per-access context, attach/detach cycles, and orphan `_REG` behavior.
- The file has no single top-level feature guard, but some code paths depend on space-specific handler support configured elsewhere.
