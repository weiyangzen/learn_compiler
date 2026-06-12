# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/support/seven.py

## Purpose
`seven.py` provides Python compatibility helpers for command execution and byte/string conversions used by the LLDB test suite.

## Important APIs/Data Structures
`get_command_output(command)` runs a shell command and returns stripped text output, falling back to captured output on nonzero exit. `bitcast_to_string` and `bitcast_to_bytes` use Latin-1 to preserve raw byte values across string conversion. `unhexlify` and `hexlify` return string representations around `binascii` conversions.

## Control Flow
Command output uses `subprocess.check_output(..., shell=True, universal_newlines=True)` and catches `CalledProcessError`. Encoding helpers are straight-line conversions.

## Dependencies
It imports `binascii` and `subprocess`.

## Integration Points
`dotest.py` uses `get_command_output` for Apple tool discovery. Builder and support code can use the bitcast helpers when tests need byte-preserving strings.

## Risks
Shell command execution inherits quoting and injection risks if callers pass untrusted strings. Returning error output instead of raising can mask command failure unless callers separately validate the result.

## Test/Build Signals
Signals include successful xcrun/dsymutil lookup during test setup and stable byte-preserving hex conversions in tests that compare protocol or binary data as strings.
