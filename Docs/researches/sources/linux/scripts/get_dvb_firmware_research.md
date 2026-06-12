# Research: sources/linux/scripts/get_dvb_firmware

## Purpose
This Perl script downloads or extracts legacy DVB/video firmware blobs from vendor archives and writes firmware files suitable for installation under system firmware directories.

## Important APIs/Data Structures
`@components` lists supported component names and dispatches by `eval($cid)`. Each component subroutine defines URLs, hashes, archive paths, byte offsets, lengths, output filenames, and temporary directories. Utility routines include `checkstandard()`, `checkunshield()`, `wgetfile()`, `unzip()`, `unshield()`, `verify()`, `copy()`, `extract()`, `appendfile()`, and `delzero()`.

## Control Flow
The script requires exactly one component argument, matches it against `@components`, then runs the corresponding subroutine. Most component handlers verify tools, download a source archive if absent, unpack it, extract a full file or byte range, verify MD5 hashes, and copy or assemble the final firmware. Unknown components print supported names and exit.

## Dependencies
It depends on Perl, `File::Temp`, `IO::Handle`, external commands `wget`, `unzip`, `md5sum`, `cp`, and sometimes `unshield`. It also depends on many external vendor/linuxtv URLs and fixed binary offsets.

## Integration Points
This is a user-facing helper in `scripts/`; it is not part of normal kernel compilation. Its outputs match firmware names expected by DVB and media drivers.

## Risks
Remote URLs may disappear, licenses may constrain redistribution, MD5 is integrity-only legacy checking, and `eval($cid)` relies on strict component whitelisting. Binary offsets are fragile against vendor archive changes.

## Test/Build Signals
Signals are successful command availability checks, downloads or reuse of local archives, matching MD5 hashes, produced firmware filenames, and nonzero exits on unknown components, missing tools, extraction failure, or hash mismatch.
