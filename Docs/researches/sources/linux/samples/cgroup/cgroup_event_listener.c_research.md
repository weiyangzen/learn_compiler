# Research: sources/linux/samples/cgroup/cgroup_event_listener.c

## Purpose
- Legacy cgroup v1 eventfd listener that registers for a cgroup control-file threshold/event and prints when the event crosses.

## Important APIs/Data Structures
- `USAGE_STR` defines the required `<path-to-control-file> <args>` invocation.
- `eventfd()` creates the notification fd passed to cgroup event control.
- `cgroup.event_control` is opened next to the supplied control file.
- The registration line is `<eventfd> <control-fd> <args>` written to `cgroup.event_control`.

## Control Flow
- `main()` opens the target control file, derives the event-control path with `dirname()`, opens event-control, creates an eventfd, writes the registration, then reads notifications forever.
- On each eventfd read, it checks whether the cgroup still exists and prints `<control> <args>: crossed`.
- If `cgroup.event_control` disappears, the loop reports removal and exits.

## Dependencies
- Depends on cgroup v1 event notification files, eventfd, and sufficient permissions to open/write cgroup control files.
- Uses libc `err()`/`errx()` for fatal diagnostics.

## Integration Points
- Built by `samples/cgroup/Makefile` as a cgroup sample utility.
- Integrates with kernel cgroup event notification ABI rather than polling control files manually.

## Risks
- This targets cgroup v1-style `cgroup.event_control`, not cgroup v2 `memory.events`.
- `dirname(argv[1])` may modify the argument string, which is acceptable here but can surprise refactors.

## Test/Build Signals
- Success is a running listener printing `crossed` messages as configured events fire.
- Failure exits through `err()` with open, write, eventfd, or read diagnostics.
