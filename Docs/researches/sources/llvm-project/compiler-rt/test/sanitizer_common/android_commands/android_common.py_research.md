# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/android_commands/android_common.py

## Purpose
supports the compiler-rt test harness by running or preparing the `android_common` command path; notable runtime/API touchpoints include `close`, `open`, `read`.

## Important APIs/Data Structures
Targeted APIs/symbols: `close`, `open`, `read`. Local functions/classes: `host_to_device_path(path)`, `adb(args, attempts=1, timeout_sec=600)`, `pull_from_device(path)`, `push_to_device(path)`.

## Control Flow
Defined entry/helper units include `host_to_device_path(path)`, `adb(args, attempts=1, timeout_sec=600)`, `pull_from_device(path)`, `push_to_device(path)`. Control flow notable for subprocess execution.

## Dependencies
direct includes/imports: `os`, `time`; Android device/emulator command environment.

## Integration Points
This command helper is consumed indirectly by lit substitutions for remote/platform execution.

## Risks
platform availability and OS-version differences.

## Test/Build Signals
Source size: 52 lines, 1202 bytes. No inline lit directives were found; behavior is driven by the containing lit configuration or included as helper/build input.
