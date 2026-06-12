# Research: sources/linux/fs/vboxsf/vboxsf_wrappers.c

## Purpose
`vboxsf_wrappers.c` wraps VirtualBox HGCM shared-folder service calls in Linux-friendly helper functions. It handles connecting/disconnecting to the `VBoxSharedFolders` service, populating HGCM parameter structs, issuing calls, translating VirtualBox status codes to `errno`, and returning updated out parameters.

## Important APIs/data structures
The file exports `vboxsf_connect()`, `vboxsf_disconnect()`, `vboxsf_map_folder()`, `vboxsf_unmap_folder()`, `vboxsf_create()`, `vboxsf_close()`, `vboxsf_remove()`, `vboxsf_rename()`, `vboxsf_read()`, `vboxsf_write()`, `vboxsf_dirinfo()`, `vboxsf_fsinfo()`, `vboxsf_readlink()`, `vboxsf_symlink()`, `vboxsf_set_utf8()`, and `vboxsf_set_symlinks()`. It uses the global `vboxsf_client_id` and `SHFL_REQUEST` requestor flags. Protocol structs come from `shfl_hostintf.h`.

## Control flow
`vboxsf_connect()` gets the guest device, connects to the local HGCM service, and stores the client ID. `vboxsf_call()` is the common call path: get guest device, call `vbg_hgcm_call()`, optionally return raw status, and translate status to `errno`. Each wrapper initializes its specific parameter struct with root, path pointer, handle, flags, offsets, buffers, and sizes, then calls the relevant `SHFL_FN_*`. Read/write/list/info wrappers copy updated byte counts or file counts back to callers.

## Dependencies
The wrappers depend on VirtualBox guest device APIs from `linux/vbox_utils.h`, VirtualBox error translation from `linux/vbox_err.h`, HGCM parameter definitions, and shared-folder protocol constants. They also depend on callers to pass kernel-addressable buffers with correct lifetimes and sizes.

## Integration points
All vboxsf VFS paths use this file to communicate with the host: `super.c` connects/maps/statfs, `dir.c` creates/lists/removes/renames/symlinks, `file.c` opens/reads/writes/closes/readlinks, and `utils.c` stats and updates metadata. Errors from this file are surfaced directly through VFS operations.

## Risks
The VirtualBox create API can report logical failure through returned handles and result fields even when the HGCM call returns success; callers must inspect those fields. Guest device removal returns `-ESHUTDOWN`, so callers need robust error propagation. Host-version compatibility matters for map-folder and symlink support. Buffer sizes and pointer directions must match the HGCM ABI or host calls can fail or corrupt data.

## Test/build signals
Runtime testing requires a VirtualBox guest. Signals include successful HGCM connect/disconnect, mount mapping, file create/open/close, read/write byte count updates, directory listing end-of-directory translation, statfs info, readlink/symlink support, and behavior when the guest device is unavailable or the host is too old.
