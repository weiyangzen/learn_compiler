# Research: sources/linux/scripts/build-version

## Purpose

`build-version` increments the kernel build number stored in `.version` and prints the new value.

## Important APIs and Data Structures

- Reads `prev_ver` from `.version` if present.
- Uses `expr ${prev_ver} + 1` to compute `ver`.
- Writes the new number back to `.version` and echoes it.

## Control Flow

The script tries to read and increment `.version`. If reading or numeric incrementing fails, it falls back to `ver=1`. It then overwrites `.version` with the selected value and prints the same value to stdout.

## Dependencies

It depends on POSIX shell, `cat`, `expr`, and write access to the current working directory. Its behavior is relative to the directory from which kbuild invokes it.

## Integration Points

kbuild uses this value as part of generated version metadata during kernel builds. The `.version` file acts as persistent state between builds in the object tree.

## Risks

The update is not atomic across concurrent invocations. Non-numeric `.version` content resets the build number to one. Running from the wrong directory updates the wrong `.version` file.

## Test and Build Signals

Signals include `.version` being created when absent, incrementing on repeated invocations, and generated kernel version metadata reflecting the printed build version.
