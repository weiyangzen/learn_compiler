# Research: sources/linux/scripts/tools-support-relr.sh

## Purpose
`tools-support-relr.sh` tests whether the configured linker, nm, and objcopy support RELR packed relative relocations well enough for the build.

## Important APIs/Data Structures
It uses a temporary base file from `mktemp`, compiles a trivial C object, links it as shared with RELR options, checks `nm` stderr behavior, and converts the result to binary with `objcopy`.

## Control Flow
The script writes a small C snippet to `$CC -c`, tries `$LD ... --pack-dyn-relocs=relr`, falls back to `$LD ... -z pack-relative-relocs` and rejects linkers that only print an unsupported-option message, asserts `$NM` emits no stderr, then runs `$OBJCOPY -O binary`.

## Dependencies
It depends on shell `-eu`, `mktemp`, `trap`, and environment variables `CC`, `LD`, `NM`, and `OBJCOPY`.

## Integration Points
Kbuild can use this as a feature probe before enabling packed relative relocations.

## Risks
Tool behavior differs between GNU binutils and LLD; the script encodes known quirks such as old LLD option names and GNU nm's zero exit with RELR-related stderr.

## Test/Build Signals
Exit zero means all probed tools handled the RELR workflow. Any failed compile, link, nm stderr, or objcopy conversion exits nonzero.
