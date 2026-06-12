# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldb_pylint_helper.py

## Purpose
This helper configures `sys.path` so pylint can analyze LLDB Python test files from different source trees. It finds the local `packages/Python` test infrastructure and, when possible, the active `lldb` Python module directory reported by `lldb -P`.

## Important APIs/Data Structures
- `add_lldb_test_paths(check_dir)` is the top-level entry point; it calls both package-path and module-path setup.
- `add_lldb_test_package_paths(check_dir)` walks upward from `check_dir` until it finds `packages/Python`, then prepends that path and `packages/Python/test_runner/lib` to `sys.path`.
- `add_lldb_module_directory()` invokes `xcrun lldb -P` on Darwin, `lldb.exe -P` on Windows, or `lldb -P` elsewhere, strips the output, and prepends it to `sys.path`.
- The nested `child_dirs()` helper is present but unused.

## Control Flow
The intended flow is a pylint init hook that imports this module and calls `add_lldb_test_paths(os.getcwd())`. The helper first resolves local test packages by walking parent directories, then attempts to locate the LLDB Python module through the command-line debugger. Failures to find the module are caught broadly and printed rather than raised, leaving at least the test package path setup in place.

## Dependencies
The file uses only standard modules: `os`, `platform`, `subprocess`, and `sys`. It has no direct LLDB Python imports, which is deliberate because its job is to make those imports discoverable to pylint.

## Integration Points
It integrates with developer-local `.pylintrc` init hooks and with any lint invocation run from inside an LLDB source tree. It assumes the repository layout containing `packages/Python` and the LLDB command-line tool's `-P` option.

## Risks
The module path may come from a system or Xcode-selected LLDB rather than the build tree being edited, so pylint may miss newly added SB API methods. The Windows and non-Darwin subprocess calls use `shell=True` with list arguments, which is unusual and can behave differently across Python/platform versions. A failed `lldb -P` lookup is non-fatal and only printed, so lint diagnostics may later be confusing.

## Test/Build Signals
Validation is manual: run pylint from a test directory and confirm LLDB-specific imports resolve. There is no build product and no direct unit test. Observable signals are `sys.path` contents, absence of import errors, and any printed `failed to find python path` warning.
