# Research: sources/gcc/libgcobol/gfileio.cc

## Purpose
`gfileio.cc` is the main `libgcobol` file-I/O implementation. It initializes `cblc_file_t` control blocks, translates COBOL file semantics into host `FILE*` and filesystem operations, manages sequential/relative/indexed organizations, maintains file status and exception state, and exposes the exported `__gg__file_*` entry points used by generated programs.

## Important APIs/data structures
- Error/status helpers:
  - `handle_ferror`
  - `handle_errno`
  - `establish_status`
  - `__gg__set_user_status`
- Filename and initialization helpers:
  - `establish_filename`
  - `__gg__file_init`
  - `max_value`
- Organization-specific engines:
  - relative: `relative_file_parameters_get`, `relative_file_start/read/write/rewrite/delete*`
  - indexed: `file_indexed_make_key`, `indexed_file_start/read/write/rewrite/delete`, `file_indexed_open`, `file_indexed_close`
  - sequential/line sequential: `sequential_file_read/write/rewrite`, `line_sequential_file_read`
- Dispatch layer:
  - internal implementations `__io__file_open/close/start/read/write/rewrite/delete/remove`
  - public wrappers `__gg__file_open/close/start/read/write/rewrite/delete/remove`
- Interface abstraction:
  - `gcobol_io_t` function-pointer table
  - `gcobol_fileops()` and `gcobol_io_funcs()`
- State carried through `cblc_file_t` and `supplemental_t`, especially `prior_op`, `prior_read_location`, `io_status`, `flags`, in-memory indexed-file maps, and relative-file hole tracking.

## Control flow
- File lifecycle starts with `__gg__file_init`, which fills the control block, derives delimiter/stride from the selected charmap, and normalizes default access mode.
- `__gg__file_open` resolves the COBOL filename through `establish_filename`, then delegates through `gcobol_io_t` into `__io__file_open`, which validates state and calls `__gg__file_reopen` when needed.
- Operation entry points dispatch by organization and access mode:
  - `__io__file_start` permits only indexed/relative files in valid modes, then calls `relative_file_start` or `indexed_file_start`.
  - `__io__file_read` handles optional-file edge cases and routes to line sequential, sequential, relative, or indexed read logic.
  - `__io__file_write` validates mode, optionally derives record length from a COBOL field, and routes to sequential, relative, or indexed write logic.
  - rewrite/delete/remove follow similar validation-plus-dispatch patterns.
- After each operation, `establish_status` converts either a preselected COBOL status or `errno`-backed `FsErrno` into the final status word, stores it into the status field, and calls exception propagation helpers.
- Indexed files are special: `file_indexed_open` rebuilds in-memory multimap indexes from the file contents, and later indexed operations mutate those maps rather than using a standalone B-tree implementation.
- The bottom of the file wraps the internal implementation in a replaceable function-table interface so alternative I/O backends could be linked in later.

## Dependencies
- Includes generated/platform headers: `config.h`, `libgcobol-fp.h`.
- Includes runtime headers: `ec.h`, `io.h`, `common-defs.h`, `gcobolio.h`, `libgcobol.h`, `gfileio.h`, `charmaps.h`.
- Uses libc and POSIX facilities: `FILE*`, `fstat`, `fileno`, `mmap` headers, `fcntl`, `unistd`, `errno`, `warnx`, `abort`.
- Depends heavily on runtime helpers defined elsewhere, such as:
  - `__gg__file_status_word`
  - `__gg__int128_to_field`
  - `__gg__set_exception_file`
  - `__gg__binary_value_from_field`
  - `__gg__power_of_ten`
  - `__gg__get_charmap`
  - `__gg__iconverter`
  - `__gg__abort`

## Integration points
- This is the implementation behind the function prototypes exported in `gfileio.h`.
- It consumes the ABI from `gcobolio.h`; generated programs pass `cblc_file_t` and `cblc_field_t` objects directly into these entry points.
- `constants.cc` contributes reusable fields and device-name literals that can flow into filename resolution and status propagation.
- Exception/status integration is shared with `ec.h` and the broader runtime exception table infrastructure.
- The `gcobol_io_t` indirection makes this file the default backend while leaving room for alternate implementations at link time.

## Risks
- The file is large and highly stateful, so invariants such as `prior_op`, `prior_read_location`, `file_flag_existed_e`, and `mode_char` are easy to break during maintenance.
- Indexed-file support uses in-memory `multimap` indexes rebuilt on open, which is expedient but raises scalability, persistence, and recovery concerns compared with a dedicated index format.
- Relative and indexed logic contain many organization-specific edge cases and status-code branches; subtle mismatches can surface as incorrect COBOL status words rather than obvious host errors.
- Filename resolution mixes quoted literals, environment-variable indirection, encoding conversion, trimming, and manual allocation, which increases ownership and correctness risk.
- Global/static state such as the stashed file pointer and singleton `gcobol_io` backend is not thread-isolated.

## Test/build signals
- Build signal: successful compilation requires a wide set of runtime helpers, enums, and generated configuration headers to be consistent.
- Runtime signal: correct behavior should be observable through `file->status`, `file->user_status`, `prior_op`, and exception updates after every exported operation.
- Integration signal: sequential, relative, and indexed COBOL programs should all drive the same wrappers successfully, with optional-file and invalid-key behavior matching the documented status codes.
- Performance signal: indexed open is a useful hotspot to watch because it reconstructs in-memory indexes from file contents.
- Negative signal: many failures would appear as wrong COBOL file status codes or stale internal state rather than direct system-call errors.
