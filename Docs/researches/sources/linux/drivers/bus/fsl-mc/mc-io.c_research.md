# Research: sources/linux/drivers/bus/fsl-mc/mc-io.c

## Purpose
Owns MC portal lifecycle. It creates/destroys `struct fsl_mc_io` objects around mapped MC portals, optionally binds them to DPMCP objects, and allocates/free dynamic portals from a DPRC resource pool.

## Important APIs/data structures
- `fsl_create_mc_io()`: allocate, initialize, map, and optionally associate an MC I/O object with a DPMCP device.
- `fsl_destroy_mc_io()`: inverse teardown for mapped portal state and optional DPMCP association.
- `fsl_mc_portal_allocate()` / `fsl_mc_portal_free()`: exported helpers to rent and return a portal from a DPRC's DPMCP resource pool.
- `fsl_mc_io_set_dpmcp()` / `fsl_mc_io_unset_dpmcp()`: internal helpers that open/close the DPMCP object and connect it with the `fsl_mc_io`.
- Uses `struct fsl_mc_resource` and `struct fsl_mc_device` fields such as `resource`, `regions`, and `consumer_link`.

## Control flow
- `fsl_create_mc_io()`:
  - allocates `struct fsl_mc_io`
  - stores portal address/size/flags
  - initializes either a raw spinlock or mutex based on atomic-context usage
  - reserves and maps the portal MMIO resource
  - optionally opens a DPMCP object and binds it to the new `mc_io`
- `fsl_destroy_mc_io()`:
  - closes the DPMCP if one is attached
  - unmaps and releases the portal region
  - frees the `mc_io`
- `fsl_mc_portal_allocate()`:
  - resolves the relevant DPRC bus for the target object
  - allocates a `FSL_MC_POOL_DPMCP` resource
  - checks DPMCP firmware version against the minimum supported version
  - creates a new `mc_io` around the DPMCP MMIO region
  - creates a consumer `device_link` unless the consumer is the DPRC itself
- `fsl_mc_portal_free()` validates that the `mc_io` still points at a DPMCP pool resource, destroys the `mc_io`, returns the pool resource, and clears the stored consumer link.

## Dependencies
- MMIO resource helpers: `devm_request_mem_region()`, `devm_ioremap()`, `devm_iounmap()`, `devm_release_mem_region()`.
- DPMCP command wrappers declared in `fsl-mc-private.h`.
- DPRC resource allocator via `fsl_mc_resource_allocate()` / `fsl_mc_resource_free()`.
- Linux device links for lifetime coupling between MC devices and borrowed DPMCP portals.

## Integration points
- Root portal creation is used directly by `fsl-mc-bus.c`.
- Dynamic portals are used by `fsl-mc-uapi.c` and potentially any MC child code needing a dedicated portal.
- All actual command transport later flows through `mc_send_command()` using the `fsl_mc_io` built here.

## Risks
- Portal borrowing depends on DPMCP resource-pool integrity; stale `resource->data` or version mismatches block command access.
- Atomic vs sleepable locking is selected once at creation, so callers must request the right portal type for their execution context.
- `fsl_mc_portal_free()` quietly returns if the attached resource metadata no longer matches expectations, which can leak portals.
- Device-link creation failure causes full rollback even though the portal itself is valid.

## Test/build signals
- `EXPORT_SYMBOL_GPL()` on portal allocate/free indicates external use within the MC subsystem.
- Runtime validation is visible through error logs for failed memory-region reservation, mapping, DPMCP open/close, unsupported versions, or link creation.
- Correct behavior is confirmed when portal-backed commands succeed and the DPMCP pool count recovers after frees.
