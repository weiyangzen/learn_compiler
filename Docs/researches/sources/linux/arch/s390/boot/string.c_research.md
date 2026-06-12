# Research: sources/linux/arch/s390/boot/string.c

## Purpose
This file supplies a boot-safe string and parsing helper set. It includes the shared arch/s390 string implementation with sanitizers disabled for the early environment and locally duplicates a small set of generic helpers that the decompressor relies on for trimming, copying, and integer parsing.

## Important APIs/Data Structures
Important local functions are strncmp, sized_strscpy, memset64, skip_spaces, strim, simple_strtoull, simple_strtol, and kstrtobool. The imported arch/s390 string implementation from ../lib/string.c provides the lower-level memory and string primitives used by the rest of the boot subset.

## Control Flow
Most functions are straightforward leaf helpers. The parsing path is simple_guess_base feeding simple_strtoull and simple_strtol, while the whitespace normalization path is skip_spaces plus strim trimming the tail and returning the first non-space character.

## Dependencies
It depends on linux ctype and errno helpers and on the imported arch/s390 string source. It intentionally undefines CONFIG_KASAN and CONFIG_KMSAN before inclusion so the early string routines remain uncomplicated and sanitizer-free.

## Integration Points
ipl_parm.c relies on strim, simple_strtoull, simple_strtol, and kstrtobool for parsing early parameters. printk.c uses memset64 and general string primitives, and many boot files depend on the included imported routines transparently.

## Risks
The integer parsing helpers are deliberately small and permissive; they are suitable for early boot but do not provide the stronger validation of later kernel helpers. Because some generic functions are duplicated locally instead of imported wholesale, drift from common-kernel behavior is an ongoing maintenance risk.

## Test/Build Signals
This file is exercised indirectly by almost every command-line and logging path in the boot image. Build-time success under sanitizer-enabled kernel configurations is also a signal that the explicit CONFIG_KASAN and CONFIG_KMSAN masking is doing what the decompressor expects.
