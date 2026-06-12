# Research: sources/linux/scripts/orc_hash.sh

## Purpose
`orc_hash.sh` generates a hash macro representing ORC unwinder ABI-relevant definitions.

## Important APIs/Data Structures
It reads C preprocessor/header text from stdin and prints `#define ORC_HASH ` followed by comma-separated byte constants.

## Control Flow
An awk filter selects `ORC_REG` and `ORC_TYPE` defines plus the full `struct orc_entry` block, pipes that stable subset through `sha1sum`, and formats each hex byte as `0xNN,`.

## Dependencies
It depends on POSIX shell, `awk`, `sha1sum`, `cut`, and `sed`.

## Integration Points
The generated hash lets ORC metadata consumers detect layout/constant mismatches between producers and readers.

## Risks
The awk selection depends on source formatting, especially `struct orc_entry {` and a line starting `}`. SHA1 is used as an identifier, not a security primitive.

## Test/Build Signals
Successful output is a single C macro definition with 20 formatted SHA1 bytes.
