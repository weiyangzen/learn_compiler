# Research: sources/linux/tools/testing/selftests/kselftest/module.sh

## Purpose

`module.sh` is a generic wrapper for running an individual kernel selftest module as if it were a standalone kselftest executable.

## Important APIs and Data Structures

- `main()` parses arguments, validates root/module availability, and runs the module.
- `parse_args()` expects a human description and module name.
- `assert_root()` skips when not root.
- `assert_have_module()` checks that `modprobe -q -n` can find the module.
- `run_module()` loads the module with `modprobe`.
- `say()`, `fail()`, and `skip()` produce kselftest-style messages and exits.

## Control Flow

A small per-module script invokes `module.sh "description" module_name`. The wrapper checks arguments, requires root, verifies the module can be probed, runs `modprobe module_name`, and exits pass or fail based on modprobe status.

## Dependencies

It depends on `/bin/sh`, `id`, `modprobe`, root privileges for loading modules, and the named kernel module being available.

## Integration Points

Selftest directories can create tiny wrapper scripts around this shared helper instead of duplicating module-load boilerplate. Kselftest consumes its pass/fail/skip exit codes.

## Risks

The helper only loads the module; it does not unload it or inspect module-specific output. Tests that require parameters, cleanup, or detailed validation need custom wrappers.

## Test and Build Signals

Runtime signals are skip for non-root or missing module, pass when `modprobe` succeeds, and fail when loading the available module returns an error.
