# Research: sources/linux/arch/x86/lib/csum-wrappers_64.c

## Purpose
Wraps the 64-bit checksum-copy assembly routine with user-access management and simple public C APIs.

## Important APIs/Data Structures
- Defines `csum_and_copy_from_user()`, `csum_and_copy_to_user()`, and exported `csum_partial_copy_nocheck()`.
- Uses `user_access_begin()/end()` and `might_sleep()` around the usercopy variants.

## Control Flow
- Each usercopy wrapper first checks whether the access range can be opened; on failure it returns zero.
- On success it calls `csum_partial_copy_generic()` with the appropriate source/destination casting and closes the user-access window.
- The nocheck variant calls directly into the assembly backend without access-window management.

## Dependencies
- Includes `asm/checksum.h`, `linux/uaccess.h`, `asm/smap.h`, and export support.
- Depends on the assembly implementation in `csum-copy_64.S`.

## Integration Points
- Provides the C-facing checksum-copy API consumed by networking and socket code.
- Bridges SMAP/user-access policy to the architecture checksum backend.

## Risks
- Return value zero conflates access-open failure with a legitimate zero checksum, so callers must follow established kernel conventions.
- The wrappers assume the backend handles fault cases and partial-copy semantics correctly.

## Test/Build Signals
- Built with the 64-bit checksum backend when generic checksum support is disabled.
- Exported `csum_partial_copy_nocheck` and working usercopy wrappers are validated through networking/user-access tests.
