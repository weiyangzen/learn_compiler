# Research: sources/linux/tools/include/linux/kern_levels.h

## Purpose
Defines kernel log-level string macros for tools builds.

## Important APIs/data structures
`KERN_SOH`, `KERN_EMERG`, `KERN_ALERT`, `KERN_CRIT`, `KERN_ERR`, `KERN_WARNING`, `KERN_NOTICE`, `KERN_INFO`, `KERN_DEBUG`, `KERN_DEFAULT`, and `KERN_CONT`.

## Control flow
Macros expand to empty strings in this tools header, preserving string concatenation syntax without embedding kernel control characters.

## Dependencies
Standalone header.

## Integration points
Allows printk-style format strings to compile in userspace tools logging paths.

## Risks
Severity metadata is erased, so consumers must provide their own log-level handling if needed.

## Test/build signals
Compile format strings that concatenate `KERN_*` prefixes; runtime output should not contain kernel SOH markers.
