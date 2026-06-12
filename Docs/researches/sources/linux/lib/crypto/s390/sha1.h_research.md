# Research: sources/linux/lib/crypto/s390/sha1.h

## Purpose
This header installs an s390 CPACF-accelerated SHA-1 block compression routine for the generic SHA-1 library.

## Important APIs/Data Structures
It defines `sha1_blocks()` and `sha1_mod_init_arch()`. The state type is `struct sha1_block_state`, and capability state is held in the static key `have_cpacf_sha1`.

## Control Flow
`sha1_blocks()` checks the static key. If CPACF SHA-1 is available, it calls `cpacf_kimd(CPACF_KIMD_SHA_1, state, data, nblocks * SHA1_BLOCK_SIZE)`. Otherwise it delegates to `sha1_blocks_generic()`. Initialization enables the static key only when MSA is present and the KIMD SHA-1 function is queryable.

## Dependencies
The file depends on `asm/cpacf.h`, `linux/cpufeature.h`, s390 MSA feature reporting, and the generic SHA-1 implementation that provides constants and fallback compression.

## Integration Points
`sha1.c` includes this file under `CONFIG_CRYPTO_LIB_SHA1_ARCH`, replacing the generic block function while keeping the generic update/final/HMAC code.

## Risks
The accelerated routine mutates the same block state layout as the generic implementation; any layout drift would break hardware compression. Static key enablement must be conservative because there is no per-call fallback after the branch is enabled.

## Test/Build Signals
SHA-1 and HMAC-SHA1 library tests, FIPS self-test behavior, and successful s390 CPACF builds validate this hook.
