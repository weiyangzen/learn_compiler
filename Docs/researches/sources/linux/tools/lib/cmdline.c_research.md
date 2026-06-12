# Research: sources/linux/tools/lib/cmdline.c

## Purpose
Provides the tools copy of the kernel `memparse` helper for parsing numeric strings with binary memory-size suffixes.

## Important APIs/Data Structures
Exports `unsigned long long memparse(const char *ptr, char **retptr)`. It parses the base integer with `strtoll`, then applies suffix multipliers for K, M, G, T, P, and E by repeated left shifts of 10 bits. It defines a local `fallthrough` macro using `__has_attribute`.

## Control Flow
The function parses a number and switches on the first unparsed character. Suffix cases intentionally fall through from largest to smallest, so `G` shifts by 30, `M` by 20, and `K` by 10. If a suffix is consumed, `endptr` advances once. The final pointer is optionally returned.

## Dependencies
Uses libc `strtoll` and compiler fallthrough support. It is independent of the rest of libperf/libbpf.

## Integration Points
Tools code can use this as a kernel-compatible parser for command-line memory sizes.

## Risks
Left shifts can overflow silently. `strtoll` permits negative input before conversion to unsigned return type. Only single-letter binary suffixes are handled; trailing `B` is not consumed.

## Test/Build Signals
Tests should cover decimal/hex bases, suffixes in both cases, no suffix, retptr position, negative and overflow inputs, and unsupported trailing characters.
