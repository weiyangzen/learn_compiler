# Research: sources/linux/kernel/trace/trace_probe_kernel.h

## Purpose
`trace_probe_kernel.h` provides low-level inline helpers for safely reading kernel or user memory when probe fetch instructions collect strings or raw memory. It exists separately because `trace_probe_tmpl.h` is included in multiple probe implementations with special include ordering.

## Important APIs/Data Structures
- `fetch_store_strlen_user()` measures a user string with `strnlen_user_nofault()`.
- `fetch_store_strlen()` measures a kernel string with byte-by-byte `copy_from_kernel_nofault()`, optionally dispatching to the user helper on architectures with non-overlapping address spaces.
- `set_data_loc()` writes the trace-event `__data_loc` value after a string copy.
- `fetch_store_string_user()` and `fetch_store_string()` copy user/kernel strings into the dynamic data area described by a data-location field.
- `probe_mem_read_user()` and `probe_mem_read()` wrap nofault memory copying for raw fetches.

## Control Flow
- String fetches first use the current data-location value as a max length and relative destination offset.
- Copy helpers write into the dynamic data area, normalize negative copy lengths to zero for the recorded location, and return the underlying copy result.
- Raw memory helpers select user or kernel access based on explicit user fetches or architecture address-space checks.

## Dependencies
- Must be included after `trace_probe.h` so macros like `MAX_STRING_SIZE`, `make_data_loc()`, `get_loc_len()`, and `get_loc_data()` are available.
- Uses nofault user/kernel copy APIs and `TASK_SIZE` when `CONFIG_ARCH_HAS_NON_OVERLAPPING_ADDRESS_SPACE` is enabled.

## Integration Points
- Used by fetch execution templates in `trace_probe_tmpl.h` and by concrete kprobe/eprobe/fprobe implementations that instantiate fetch processing.
- It is part of the safety boundary between arbitrary probed addresses and trace record construction.

## Risks
- Incorrect data-location arithmetic can corrupt dynamic string output or point trace readers at the wrong record bytes.
- Address-space auto-selection is architecture-sensitive; mistaken user/kernel classification changes fault handling.
- String data may change between size calculation and copy, so callers must tolerate copy lengths differing from earlier estimates.

## Test/Build Signals
- Build failures will show up in probe implementations that include the template stack.
- Runtime signals include dynamic probe string fetches producing valid `__data_loc` fields, nofault failures being rendered as empty/fault strings, and no crashes when probing invalid addresses.
