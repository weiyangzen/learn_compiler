# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_devlink.h

## Purpose

`rvu_devlink.h` declares the private data structures and exported entry points used by the RVU AF devlink implementation. It is the local contract between the core RVU driver and `rvu_devlink.c`, defining how NPA/NIX devlink health reporters store interrupt context, work items, and devlink reporter handles.

## Important APIs and Data Structures

- `RVU_REPORTERS(_name)` is a helper macro that defines a static `struct devlink_health_reporter_ops` named `rvu_<name>_reporter_ops`. It binds `.name`, `.recover`, and `.dump` to functions following the `rvu_<name>_recover` and `rvu_<name>_dump` naming convention.
- `enum npa_af_rvu_health` lists the four NPA AF health classes: RVU interrupt, general interrupt, error interrupt, and RAS interrupt.
- `struct rvu_npa_event_ctx` stores the latest raw NPA interrupt register values for those classes.
- `struct rvu_npa_health_reporters` owns the NPA event context, four devlink health reporter handles, and four work items.
- `enum nix_af_rvu_health` lists the equivalent four NIX AF health classes.
- `struct rvu_nix_event_ctx` stores the latest raw NIX interrupt register values for those classes.
- `struct rvu_nix_health_reporters` owns the NIX event context, four devlink health reporter handles, and four work items.
- `struct rvu_devlink` is devlink private state: the `struct devlink *`, the owning `struct rvu *`, the workqueue pointer, and the NPA/NIX reporter groups.
- `rvu_register_dl(struct rvu *rvu)` and `rvu_unregister_dl(struct rvu *rvu)` are the exported lifecycle APIs.

## Control Flow

The header itself has no executable control flow, but it shapes the control flow in `rvu_devlink.c`. `rvu_register_dl()` allocates a `struct rvu_devlink` as devlink private data, then fills the reporter group pointers declared here. Interrupt handlers update the event context fields, queue the corresponding work item, and the work item reports through the matching devlink health reporter pointer. Dump and recover callbacks use the enum values to choose which saved register field to format or re-enable.

The `RVU_REPORTERS()` macro enforces a naming convention: adding a new reporter requires matching `_dump` and `_recover` functions before using the macro.

## Dependencies

This header depends on kernel definitions for `struct devlink`, `struct devlink_health_reporter`, and `struct work_struct`, and on the RVU core definition of `struct rvu`. It is intended to be included from RVU AF code that already has access to the relevant kernel headers. The structure fields are tightly coupled to `rvu_devlink.c`, which allocates, initializes, and destroys them.

## Integration Points

The public integration point is the pair of lifecycle functions called by the RVU AF probe/remove path. The private integration point is `struct rvu_devlink`, stored in `rvu->rvu_dl`, which allows interrupt handlers, devlink callbacks, and unregister paths to navigate between the RVU device, devlink instance, workqueue, and reporter state.

The NPA and NIX event context structures are also integration contracts between interrupt handlers and health dump/recover callbacks: handlers write raw register values, dumps decode them for userspace, and recover callbacks use them to decide which masks to re-enable.

## Risks

- The header exposes only one `devlink_wq` pointer for both NPA and NIX reporter groups, although each group in the implementation attempts to create a workqueue. This creates an ownership/lifetime ambiguity.
- Event contexts store one raw value per interrupt class and do not include timestamps, counters, or locking. Repeated events can overwrite previous context before userspace reads a dump.
- The reporter structures assume all four reporter classes exist for each block. Partial allocation failure paths in the implementation must handle null or error pointers carefully.
- The macro-based reporter declaration hides function-name coupling; renaming a dump or recover function without updating the macro use will fail at build time but may not be obvious from the call site.

## Test and Build Signals

The primary build signal is that `rvu_devlink.c` compiles with this header: all reporter macro expansions must find matching dump and recover functions, and all devlink/workqueue types must be visible. Runtime signals are indirect: successful `rvu_register_dl()` allocation initializes `rvu->rvu_dl`, health reporters receive non-null event contexts, queued work items report through valid reporter handles, and `rvu_unregister_dl()` can tear down the structures without use-after-free or leaks.
