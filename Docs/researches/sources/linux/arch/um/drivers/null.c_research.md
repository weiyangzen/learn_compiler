# Research: sources/linux/arch/um/drivers/null.c

## Purpose
Channel backend that connects a UML line to `/dev/null` semantics on the host.

## Important APIs/data structures
Exports `null_ops` built from `null_init`, `null_open`, `null_read`, and `null_free`.

## Control flow
Initialization ignores its config suffix, open returns an `O_RDWR` handle on `DEV_NULL`, reads always fail with `-ENODEV`, and writes are delegated to the generic write helper which discards into the null device.

## Dependencies
Depends on `chan_user.h`, `os.h`, and the `DEV_NULL` macro injected by the makefile.

## Integration points
Selectable through `NULL_CHAN` and used by the generic channel parser in `chan_kern.c`.

## Risks
Very low, though the backend relies on the build-time `DEV_NULL_PATH` plumbing being correct.

## Test/build signals
Signals are clean config parsing and successful write/discard behavior with no incoming data.
