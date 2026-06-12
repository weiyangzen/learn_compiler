# Research: sources/linux/certs/blacklist.h

## Purpose
Declares the compiled-in blacklist hash table so the blacklist keyring implementation can preload static hash strings.

## Important APIs/Data Structures
- `extern const char __initconst *const blacklist_hashes[];`: null-terminated array of textual blacklist entries.

## Control Flow
There is no executable logic here. The declaration allows `blacklist.c` to iterate compiled-in hash strings during initialization.

## Dependencies
- Kernel init annotations and PKCS#7 include context.
- Implemented by `blacklist_hashes.c`.

## Integration Points
- Forms the minimal interface between generated blacklist data and blacklist-keyring initialization.

## Risks
- If the generated object does not provide a properly null-terminated array, blacklist initialization would walk invalid memory.

## Test/Build Signals
- Build-time linkage between `blacklist.c` and `blacklist_hashes.c` is the main signal.
- Functional validation occurs when `blacklist_init()` iterates the array successfully.
