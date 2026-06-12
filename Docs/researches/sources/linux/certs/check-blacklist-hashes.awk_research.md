# Research: sources/linux/certs/check-blacklist-hashes.awk

## Purpose
Validates the syntax of `CONFIG_SYSTEM_BLACKLIST_HASH_LIST` input files before they are compiled into the kernel.

## Important APIs/Data Structures
- AWK record separator `RS = ","` to parse comma-separated string literals.
- Regex checks for quoted strings, allowed prefixes (`tbs` or `bin`), lowercase hex payloads, maximum length 128, and even hex-digit count.

## Control Flow
The script treats each comma-delimited entry as one item. For every record it first ensures the token is a quoted string, then splits it into a prefix and payload, rejects unknown prefixes, rejects non-lowercase or non-hex payload characters, rejects overlength hashes, and finally rejects odd-length hashes. On the first failure it prints a descriptive error with the item index and exits nonzero; otherwise it exits successfully after processing all records.

## Dependencies
- Invoked by `certs/Makefile` during generation of `blacklist_hash_list`.
- Assumes the input file is formatted as a comma-separated list of quoted strings.

## Integration Points
- Keeps build-time blacklist data consistent with the runtime expectations in `blacklist.c`.
- Prevents malformed strings from being embedded into `blacklist_hashes.c`.

## Risks
- The validator enforces lowercase hex only, so user-supplied uppercase hashes fail even though they could be semantically equivalent.
- It only validates syntax, not whether the hashes refer to meaningful certificates or binaries.

## Test/Build Signals
- Pure build-time guard: failures appear during make when the configured blacklist file is processed.
- Useful tests include bad quoting, wrong prefixes, uppercase hex, odd-length payloads, and overlength hashes.
