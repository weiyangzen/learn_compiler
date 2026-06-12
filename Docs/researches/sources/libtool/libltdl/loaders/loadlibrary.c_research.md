# Research: sources/libtool/libltdl/loaders/loadlibrary.c

## Purpose
This file implements libltdl’s Windows loader backend around `LoadLibrary`/`GetProcAddress`, including path normalization, error-message extraction, and compatibility wrappers for thread/process error-mode APIs.

## Important APIs/data structures
- Exported loader entry point `loadlibrary_LTX_get_vtable`.
- Loader callbacks `vl_exit`, `vm_open`, `vm_close`, `vm_sym`.
- Static state:
  - `iface_id`: registered interface ID used to iterate existing handles.
  - `vtable`: singleton backend descriptor.
  - Function pointers `getthreaderrormode` and `setthreaderrormode`, initialized to wrapper probes.
  - `error_message`: cached Windows error string buffer.
- Helper functions: `loadlibraryerror`, `wrap_getthreaderrormode`, `fallback_getthreaderrormode`, `wrap_setthreaderrormode`, `fallback_setthreaderrormode`.

## Control flow
`get_vtable` lazily allocates the backend vtable and registers a loader interface ID. `vm_open` resolves the target path: if no filename is given, it loads the main module path with `GetModuleFileName`; otherwise it converts POSIX paths to Win32 on Cygwin, ensures the path fits in `MAX_PATH`, and appends a trailing `.` when no extension is present to suppress implicit `.dll` addition. It temporarily raises the thread/process error mode to suppress system dialogs during `LoadLibrary`, then restores the previous mode. After loading, it iterates existing libltdl handles for this interface and rejects a returned handle that merely aliases an already loaded module when physical loading failed. `vm_close` calls `FreeLibrary`, and `vm_sym` uses `GetProcAddress`. Helper functions lazily detect the best available Windows error-mode APIs and translate `GetLastError()` into a trimmed human-readable message.

## Dependencies
- Internal libltdl headers plus Windows headers.
- Optional Cygwin path-conversion APIs from `<sys/cygwin.h>`.
- Additional libltdl APIs not defined in this subset, including `lt_dlinterface_register` and `lt_dlhandle_iterate`.

## Integration points
- Uses the generic loader vtable API and internal error helpers.
- Integrates with libltdl’s interface-data/handle iteration machinery to detect duplicate module-handle reuse.
- Bridges Cygwin/Windows pathname differences for callers using POSIX-style paths.

## Risks
- `MAX_PATH` truncation limits path support unless long-path handling is added elsewhere.
- Duplicate-handle rejection depends on accurate iteration over existing interface handles; if that registry logic changes, false opens or false failures are possible.
- Error-mode wrappers intentionally fall back to process-global behavior on older Windows versions, which can affect unrelated code in the same process.

## Test/build signals
- Windows-specific compilation and linkage are required.
- Runtime diagnostics are stronger than other loaders because they preserve native Windows error strings.
- Correct behavior includes dialog suppression during load failures and distinct errors for open, close, and symbol-resolution failures.
