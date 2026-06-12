# Research: sources/linux/include/linux/kstrtox.h

## Purpose
This header declares safe kernel string-to-integer conversion APIs and legacy simple conversion helpers.

## Important APIs/Data Structures
Core checked APIs include `kstrtoull()`, `kstrtoll()`, `kstrtoul()`, `kstrtol()`, `kstrtouint()`, `kstrtoint()`, sized wrappers for 64/32/16/8-bit signed and unsigned integers, and `kstrtobool()`. User-copy variants parse bounded `__user` strings. Legacy `simple_strto*()` declarations remain for special cases.

## Control Flow
Callers pass a null-terminated string or user pointer/count, a base up to 16 or zero for auto-detection, and an output pointer. Checked functions return 0, `-ERANGE`, or `-EINVAL`; callers must inspect the return code. Inline long wrappers route directly to long long conversions when size/alignment match.

## Dependencies
It depends on compiler annotations, integer types, user pointer annotations, and errno values from implementation headers.

## Integration Points
The APIs are widely used by sysfs/procfs/module parameter/control paths to parse numeric configuration safely.

## Risks
Ignoring return values can use stale outputs. Unsigned parsers reject minus signs. `simple_strto*()` does not reliably detect overflow and stops at the first non-digit, so it should be used only where partial parsing is intentional.

## Test/Build Signals
Tests should cover base auto-detection, plus/minus handling, newline allowance, overflow, invalid characters, bool strings, user-copy truncation/faults, and 32/64-bit wrapper behavior.
