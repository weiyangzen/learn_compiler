# Research: sources/linux/arch/powerpc/platforms/powernv/opal-psr.c

## Purpose
`opal-psr.c` exposes firmware-managed power-shift-ratio (PSR) controls through sysfs, giving userspace a per-handle interface to read and update PSR values.

## Important APIs/Data Structures
- `struct psr_attr`: stores the OPAL handle plus the `kobj_attribute`.
- `psr_show()` / `psr_store()`: async OPAL get/set wrappers serialized by `psr_mutex`.
- `psr_attrs`: dynamic array sized to the number of DT children.

## Control Flow
- `opal_psr_init()` locates the `ibm,opal-power-shift-ratio` node, allocates attribute storage, creates `/sys/firmware/opal/psr`, and iterates child nodes.
- Each child provides a `handle` and `label`; the label becomes the sysfs filename and the handle becomes the OPAL object id.
- Reads and writes acquire an async token, perform `opal_get_power_shift_ratio()` or `opal_set_power_shift_ratio()`, wait if necessary, and translate return codes through `opal_error_code()`.

## Dependencies
- OPAL async completion support and PSR firmware calls.
- Linux OF and sysfs/kobject APIs.

## Integration Points
- Invoked from `opal_init()` after `opal_kobj` exists.
- User interface lives under the OPAL firmware sysfs tree and mirrors the PowerCap pattern with simpler per-file attributes.

## Risks
- Firmware handle discovery is entirely DT-driven.
- Failure partway through sysfs creation tears down the kobject and backing array but does not attempt fine-grained rollback of already-created files.
- Input validation is minimal and leaves legal-value checking to firmware.

## Test/Build Signals
- Expected signal is creation of readable/writable files under `/sys/firmware/opal/psr`.
- Errors during token allocation, async wait, or sysfs file creation are logged.
