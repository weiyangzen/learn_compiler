# Research: sources/linux/drivers/devfreq/governor_userspace.c

## Purpose
`governor_userspace.c` implements a manual devfreq governor that lets userspace set the requested frequency explicitly through sysfs.

## Important APIs/data structures
- `struct userspace_data`:
  - `user_frequency`
  - `valid`
- Governor callbacks:
  - `devfreq_userspace_func()`
  - `devfreq_userspace_handler()`
- Governor-specific sysfs group:
  - attribute `set_freq`
  - group name `DEVFREQ_GOV_USERSPACE`

## Control flow
- On `DEVFREQ_GOV_START`, `userspace_init()` allocates `struct userspace_data`, attaches it to `devfreq->governor_data`, and creates the per-governor sysfs group.
- `set_freq_store()` parses a user-supplied value, stores it under `devfreq->lock`, marks it valid, and calls `update_devfreq()` so the device target changes immediately.
- `devfreq_userspace_func()` returns:
  - the user-specified frequency if valid
  - otherwise `df->previous_freq`, effectively holding the current rate until userspace writes a value
- On `DEVFREQ_GOV_STOP`, `userspace_exit()` removes the sysfs group and frees the governor-private data.

## Dependencies
- Devfreq core, sysfs, kstrtox parsing, mutex locking, and standard kernel allocation helpers.

## Integration points
- Drivers choose this governor when they want manual control only.
- Userspace interacts through `.../<devfreq device>/userspace/set_freq`.

## Risks
- No autonomous policy exists; if userspace never writes `set_freq`, the governor just preserves the current frequency.
- Requests are still filtered by the core and device OPP logic, so written values may map to a nearby OPP rather than exactly matching the requested number.
- The sysfs group is governor-lifecycle-dependent; racing reads during teardown are explicitly guarded by the `kobj.sd` check.

## Test/build signals
- Successful start creates the `userspace` sysfs group.
- Writing `set_freq` and observing an immediate target update is the main runtime signal.
