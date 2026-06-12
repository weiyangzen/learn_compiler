# Research: sources/linux/drivers/md/dm-verity-verify-sig.h

## Purpose
`dm-verity-verify-sig.h` declares the optional root-hash signature verification interface for dm-verity and provides compile-time stubs when signature verification is disabled.

## Important APIs/Data Structures
- `DM_VERITY_ROOT_HASH_VERIFICATION` and `DM_VERITY_ROOT_HASH_VERIFICATION_OPT_SIG_KEY` define diagnostic text and the `root_hash_sig_key_desc` table option.
- `struct dm_verity_sig_opts` carries parsed signature size and bytes during constructor processing.
- Enabled declarations include root-hash verification, option recognition/parsing, option cleanup, and module init/exit hooks.
- Disabled builds set `DM_VERITY_ROOT_HASH_VERIFICATION_OPTS` to zero and return permissive/no-op stubs except option parsing, which returns `-EINVAL`.

## Control Flow
The main dm-verity parser asks whether an optional argument belongs to signature verification, lets the parser consume the key description and copy signature data, verifies the root hash after mandatory arguments are parsed, then cleans up temporary option storage. Init and exit hooks are called from dm-verity module init/exit regardless of whether full support is compiled in.

## Dependencies
The header expects dm-verity structures and device-mapper argument types to be visible to users. Its behavior is controlled by `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG` and related keyring Kconfig options.

## Integration Points
`dm-verity-target.c` includes this header to keep signature handling optional without scattering preprocessor checks through constructor logic. It also uses the option count macro to calculate accepted optional feature arguments.

## Risks
The disabled stub for `verity_verify_root_hash()` returns success, so builds without the Kconfig option cannot enforce root-hash signatures even if a caller expects that policy. The enabled option count must stay aligned with parser behavior: the option name and one value consume two table arguments.

## Test/Build Signals
Compile dm-verity both with and without `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG`. Tests should confirm table parsing accepts `root_hash_sig_key_desc` only in enabled builds, cleanup is safe for partially initialized options, and init/exit stubs preserve normal dm-verity module load when signatures are disabled.
