# Research: sources/linux/drivers/dma/ioat/sysfs.c

## Purpose
`sysfs.c` exposes per-channel IOAT diagnostics and tuning through a `quickdata` kobject. It reports hardware capability/version, ring sizing/activity, and allows runtime adjustment of interrupt coalescing.

## Important APIs/Data Structures
- `struct ioat_sysfs_entry` pairs a generic `attribute` with channel-specific show/store callbacks.
- Show handlers: `cap_show()`, `version_show()`, `ring_size_show()`, `ring_active_show()`, and `intr_coalesce_show()`.
- Store handler: `intr_coalesce_store()` updates `ioat_chan->intr_coalesce`.
- Lifecycle helpers: `ioat_kobject_add()` and `ioat_kobject_del()`.
- `const struct kobj_type ioat_ktype` and `ATTRIBUTE_GROUPS(ioat)` define the sysfs namespace.

## Control Flow
- During device registration, `init.c` calls `ioat_kobject_add()`, which walks DMA channels and creates a `quickdata` child kobject under each channel device.
- Reads route through `ioat_attr_show()`, which recovers the `ioatdma_chan` from the kobject and dispatches to the registered show method.
- Writes route through `ioat_attr_store()`, which dispatches to the corresponding store method.
- Runtime interrupt coalescing changes are not immediately written to hardware here; `dma.c` notices `intr_coalesce` changes during cleanup and programs `IOAT_INTRDELAY_OFFSET`.

## Dependencies
- Depends on IOAT channel/device structures from `dma.h` and capability/register constants from `registers.h`/`hw.h`.
- Uses generic kobject/sysfs infrastructure plus DMAengine capability helpers.

## Integration Points
- Integrates with `init.c` for kobject lifecycle.
- Integrates with `dma.c` because the `intr_coalesce` field written here affects cleanup-time interrupt delay programming.
- Exposes a user-facing debugging surface for DMAengine clients and platform diagnostics.

## Risks
- `intr_coalesce_store()` uses `sscanf()` in a permissive way; malformed input handling is lightweight and may accept unexpected strings.
- `ring_active_show()` intentionally reads without locking, so values are approximate under load.
- Sysfs creation failures are tolerated per channel via `IOAT_KOBJ_INIT_FAIL`, so missing nodes may indicate partial observability rather than full driver failure.

## Test/Build Signals
- Build success requires kobject/sysfs plumbing and the IOAT type definitions to stay aligned.
- Runtime signals include successful creation of `quickdata` entries and observable updates to interrupt coalescing behavior.
- There are no dedicated tests in the file; it is validated operationally through sysfs access and normal IOAT traffic.
