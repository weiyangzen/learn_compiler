# Research: sources/linux/kernel/trace/kprobe_event_gen_test.c

## Purpose

`kprobe_event_gen_test.c` is a test module for in-kernel dynamic kprobe and kretprobe event generation. When loaded, it creates generated events targeting `do_sys_open`, enables those events, and expects trace output. When unloaded, it disables and deletes the generated events.

The module demonstrates the command-building API around `struct dynevent_cmd`, `kprobe_event_gen_cmd_start()`, `kprobe_event_add_fields()`, `kprobe_event_gen_cmd_end()`, `kretprobe_event_gen_cmd_start()`, and `kretprobe_event_gen_cmd_end()`.

## Important APIs/Data Structures

- `gen_kprobe_test` and `gen_kretprobe_test`: retained `struct trace_event_file *` handles for the generated events.
- `KPROBE_GEN_TEST_FUNC`: fixed target symbol, `do_sys_open`.
- `KPROBE_GEN_TEST_ARG0` through `KPROBE_GEN_TEST_ARG3`: architecture-specific probe argument expressions for x86, arm64, ARM, and RISC-V. Unsupported architectures set them to `NULL`.
- `trace_event_file_is_valid()`: helper that treats non-NULL, non-error event file pointers as valid.
- `test_gen_kprobe_cmd()`: creates and enables a generated kprobe event with multiple fields.
- `test_gen_kretprobe_cmd()`: creates and enables a generated kretprobe event that records `$retval`.
- `kprobe_event_gen_test_init()` and `kprobe_event_gen_test_exit()`: module lifecycle hooks.

The module relies on trace event APIs: `trace_get_event_file()`, `trace_put_event_file()`, `trace_array_set_clr_event()`, and `kprobe_event_delete()`.

## Control Flow

On module init, `kprobe_event_gen_test_init()` first calls `test_gen_kprobe_cmd()`. That function allocates a command buffer of `MAX_DYNEVENT_CMD_LEN`, initializes a `dynevent_cmd`, starts a kprobe event named `gen_kprobe_test`, appends remaining fields, finalizes command generation to create the event, looks up the trace event file in the `kprobes` system, and enables the event.

If kprobe creation succeeds, init calls `test_gen_kretprobe_cmd()`. That path follows the same allocation and command-finalization pattern but creates `gen_kretprobe_test` as a return probe with `$retval`, then looks up and enables it.

On failures after event creation, each test path releases any acquired event file reference, deletes the generated event, frees the command buffer, and returns the error. The init function has a partial cleanup path for kretprobe failure, though its cleanup is focused on `gen_kretprobe_test`.

On module exit, `kprobe_event_gen_test_exit()` disables each valid event, releases its event file reference, and deletes the generated kprobe and kretprobe events.

## Dependencies

The file includes `linux/module.h` and `linux/trace_events.h`. It depends on kprobe event generation support, dynamic event command buffers, trace arrays, and the availability of the `do_sys_open` symbol for probing.

Argument expressions are architecture dependent. The code has explicit expressions for x86, arm64, ARM, and RISC-V, and uses `NULL` for other architectures, which may limit generated field usefulness or cause API-level rejection depending on the generator behavior.

## Integration Points

The module integrates with the kernel module loader through `module_init()` and `module_exit()`. It integrates with tracefs indirectly: after `insmod`, users inspect `/sys/kernel/tracing/trace` for generated `gen_kprobe_test` and `gen_kretprobe_test` events.

It uses the top-level trace array by passing `NULL` to `trace_get_event_file()`. Events are created in the `kprobes` event system and are enabled with `trace_array_set_clr_event()` against the returned event file's trace array.

## Risks

The fixed target symbol `do_sys_open` can be architecture- or kernel-version-sensitive. If the symbol is renamed, inlined, unavailable, or not probeable, the module will fail to load.

The architecture-specific register expressions assume syscall argument placement. If calling conventions or symbol wrappers differ, generated trace fields may be wrong even if the event is created.

Unsupported architectures use `NULL` field definitions. That is intentional fallback code but may reduce test coverage or cause failure earlier than expected.

The init failure cleanup after `test_gen_kretprobe_cmd()` only handles the kretprobe side. If kprobe creation succeeds and kretprobe creation fails, the kprobe event may remain until broader module-load failure cleanup semantics or manual cleanup, depending on the loader path.

## Test/Build Signals

Build signal is successful module compilation with `CONFIG_KPROBE_EVENT_GEN_TEST` and required kprobe/trace event generation infrastructure enabled.

Runtime test is documented in the file: insert `kernel/trace/kprobe_event_gen_test.ko`, read `/sys/kernel/tracing/trace`, and expect many `gen_kprobe_test` and `gen_kretprobe_test` records. Removal through `rmmod kprobe_event_gen_test` should disable and delete both events without warnings.

Failure signals include module init returning `-ENOMEM`, command-generation errors, event lookup errors, enable errors, WARNs during disable/delete on exit, or absent generated events in the trace buffer.
