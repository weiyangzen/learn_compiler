# Research: sources/llvm-project/lldb/test/requirements.txt

## Purpose

`requirements.txt` records Python package dependencies needed to run LLDB's Python and shell test suites. It is an environment contract for developers and CI jobs preparing a Python environment for LLDB tests.

## Important APIs and Data Structures

- `psutil>=5.9.4` supports process inspection and management in tests.
- `pexpect>=4.9.0; sys_platform != 'win32'` enables pseudo-terminal interaction tests outside Windows.
- `packaging` supports version and requirement parsing.
- `swig>=4.0.0` is required for Python-related tests.
- `cryptography>=43.0.0` supports SymStore HTTPS API tests.

## Control Flow

There is no executable control flow. Pip or another Python package installer evaluates the requirement lines and the platform marker on `pexpect`. On Windows, `pexpect` is skipped because those tests are known not to work there.

## Dependencies

The file depends on Python packaging tooling that understands PEP 508 environment markers. Downstream tests depend on the packages listed here being importable in the Python interpreter selected by the LLDB build/test configuration.

## Integration Points

This file integrates with LLDB developer setup instructions, CI provisioning, and any scripts that install test dependencies before running lit. It complements lit configurations that set `PYTHONHOME` and Python paths for LLDB tests.

## Risks

Version floors can become stale relative to test expectations or upstream package compatibility. Platform markers must match the supported test matrix; an incorrect marker could install unusable packages or skip a package needed by a supported platform. Native-extension dependencies such as `cryptography` may require compatible Python, OpenSSL, and wheel availability.

## Test and Build Signals

Signals include successful `pip install -r lldb/test/requirements.txt`, absence of import failures for `psutil`, `packaging`, `swig`, and `cryptography`, and expected omission of `pexpect` on Windows. SymStore HTTPS tests and Python-driven LLDB tests are useful coverage for these dependencies.
