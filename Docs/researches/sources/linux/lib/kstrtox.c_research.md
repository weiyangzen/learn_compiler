# Research: sources/linux/lib/kstrtox.c

## Purpose
This file implements safe string-to-integer and string-to-boolean conversion helpers for kernel code, including typed range checks and userspace-copy wrappers.

## Important APIs and Data Structures
- Internal parsing: `_parse_integer_fixup_radix()`, `_parse_integer_limit()`, and `_parse_integer()`.
- Unsigned/signed conversions: `kstrtoull()`, `kstrtoll()`, `_kstrtoul()`, `_kstrtol()`, `kstrtouint()`, `kstrtoint()`, `kstrtou16()`, `kstrtos16()`, `kstrtou8()`, and `kstrtos8()`.
- Boolean conversion: `kstrtobool()` and `kstrtobool_from_user()`.
- Macro-generated user wrappers include `kstrtoull_from_user()`, `kstrtoll_from_user()`, `kstrtoul_from_user()`, `kstrtol_from_user()`, and typed int/u8/u16 variants.

## Control Flow
Radix fixup handles base autodetection: `0x` for hex, leading `0` for octal, otherwise decimal. `_parse_integer_limit()` consumes digits up to a limit, accumulates an unsigned long long, and ORs in an overflow flag when needed. Public numeric helpers handle optional signs, reject trailing characters except a final newline, and perform typed range checks before updating the result. User wrappers copy a bounded buffer from userspace, null-terminate it, and call the normal conversion helper.

## Dependencies
The file depends on ctype helpers, errno values, exported symbols, public `kstrtox` declarations, 64-bit division helpers, kernel integer types, and user access APIs. It includes the local `kstrtox.h` for internal parser prototypes and `KSTRTOX_OVERFLOW`.

## Integration Points
Kernel parameter parsing, sysfs/procfs stores, driver configuration, and other text-input paths use these helpers instead of older unchecked conversion functions. User wrappers are suited for direct parsing of small userspace-provided numeric buffers.

## Risks
The parser supports bases only up to 16 despite accepting an arbitrary `base` parameter. Unsigned helpers accept `+` but not `-`; signed helpers handle negative values separately. The result pointer is not updated on error by public helpers, so callers must check return values. User wrappers truncate input to the maximum representable binary string length plus sign/newline/terminator, which is intentional but important for callers expecting full-buffer validation.

## Test/Build Signals
There are no local KUnit tests in this file. Runtime signals are return codes: `0`, `-EINVAL`, `-ERANGE`, and `-EFAULT` for user-copy failures. Build coverage comes from exported symbol consumers and generated wrapper instantiations.
