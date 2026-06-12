# Research: sources/linux/scripts/show_delta

## Purpose
`show_delta` formats kernel log lines with printk timestamps to show time deltas between messages or relative to a chosen base time/message.

## Important APIs/Data Structures
Functions are `usage()`, `get_time()`, `convert_line()`, and `main()`. State is `last_time`, plus optional `base_str`/`base_time`. `get_time()` expects lines beginning with `[seconds]`.

## Control Flow
`main()` parses `-h` and `-b`, reads the input file, resolves the base as a numeric time or first matching message substring, then prints each line through `convert_line()`. Lines that cannot be parsed are returned unchanged.

## Dependencies
It depends on Python 3, `sys`, and the legacy `string` module calls used for split, atof, and find behavior.

## Integration Points
Developers use it on `dmesg` or saved printk logs when analyzing boot or runtime timing.

## Risks
The code carries Python 2-era `string` APIs that are not present in modern Python 3, so execution may fail unless compatibility is restored. Argument parsing uses `sys.argv.index("-b")`, which can mis-handle repeated or malformed options.

## Test/Build Signals
A good run prints lines prefixed with `[time < delta >]`. A base string that is not found exits with a diagnostic. Modern Python compatibility should be tested before relying on the script.
