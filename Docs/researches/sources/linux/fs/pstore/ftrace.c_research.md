# Research: sources/linux/fs/pstore/ftrace.c

## Purpose
`ftrace.c` records function-call trace records into the active pstore backend and exposes a debugfs knob to enable or disable persistent ftrace recording.

## Important APIs/Data Structures
Key APIs are `pstore_register_ftrace()`, `pstore_unregister_ftrace()`, `decode_ip()`, and `pstore_ftrace_combine_log()`. Important data includes `pstore_ftrace_stamp`, `pstore_ftrace_ops`, `pstore_ftrace_lock`, `record_ftrace`, and the debugfs `record_ftrace` file. Records are stored as `struct pstore_ftrace_record` wrapped in `struct pstore_record`.

## Control Flow
Registration creates `debugfs/pstore`, applies the initial `record_ftrace` setting, and creates the writable knob. Enabling installs a global ftrace filter and registers `pstore_ftrace_call()`. Each ftrace callback avoids recursion and oops-in-progress paths, disables local IRQs, adjusts instruction pointers for KASLR storage rules, stamps timestamp and CPU metadata, and calls `psinfo->write()`. Unregistration disables tracing and removes debugfs entries. Log combination merges two timestamp-sorted ftrace buffers into a single ordered buffer.

## Dependencies
The file depends on ftrace, debugfs, per-CPU/SMP helpers, IRQ flag helpers, KASLR setup state, and `psinfo` from pstore core.

## Integration Points
It is registered by `platform.c` when a backend advertises `PSTORE_FLAGS_FTRACE`. `inode.c` later decodes ftrace records through `decode_ip()` and seq output. RAM and zone backends use `pstore_ftrace_combine_log()` to merge per-CPU logs.

## Risks
The callback runs in a sensitive tracing path, so recursion, IRQ state, and panic/oops behavior matter. `pstore_ftrace_stamp` is intentionally non-atomic, trading exact ordering for speed. KASLR IP adjustment must match decode behavior or symbols printed after reboot can be wrong.

## Test/Build Signals
Build requires `CONFIG_PSTORE_FTRACE`, `FUNCTION_TRACER`, and `DEBUG_FS`. Runtime signals include a debugfs `record_ftrace` knob, successful ftrace ops registration, pstore ftrace records after reboot, and sorted merged output when per-CPU buffers are used.
