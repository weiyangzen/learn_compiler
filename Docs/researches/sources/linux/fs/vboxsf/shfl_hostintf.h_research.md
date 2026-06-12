# Research: sources/linux/fs/vboxsf/shfl_hostintf.h

## Purpose
`shfl_hostintf.h` defines the VirtualBox Shared Folders host-guest protocol structures, constants, flags, and HGCM parameter layouts used by the Linux vboxsf driver. It is the ABI contract between guest kernel code and the VirtualBox host shared-folder service.

## Important APIs/data structures
Key definitions include shared-folder function numbers (`SHFL_FN_CREATE`, `SHFL_FN_READ`, `SHFL_FN_WRITE`, `SHFL_FN_LIST`, `SHFL_FN_INFORMATION`, map/unmap, rename, remove, symlink), root and object handle sentinel values, `struct shfl_string`, mode/type constants, `struct shfl_fsobjattr`, `struct shfl_fsobjinfo`, `struct shfl_createparms`, `struct shfl_dirinfo`, `struct shfl_volinfo`, and per-call HGCM parameter structs such as `shfl_create`, `shfl_read`, `shfl_write`, `shfl_list`, and `shfl_information`.

## Control flow
This header has no executable control flow. Runtime code fills the declared parameter structs, sets `vmmdev_hgcm_function_parameter` types and values, and passes them to `vbg_hgcm_call()` through wrapper functions. The `shfl_string_buf_size()` helper computes the variable-size buffer length passed to the host.

## Dependencies
It depends on `linux/vbox_vmmdev_types.h` for HGCM parameter types and size assertions. The protocol definitions are consumed by all vboxsf C files, especially `vboxsf_wrappers.c` and `utils.c`.

## Integration points
`vboxsf_wrappers.c` maps these structs directly to host calls. `utils.c` converts between `shfl_fsobjinfo` and Linux inodes, and `dir.c` parses `shfl_dirinfo` listings. `super.c` maps shared-folder names and reads volume information using these definitions.

## Risks
This file is ABI-sensitive: structure packing, field widths, size assertions, and function parameter counts must remain compatible with the VirtualBox host. Variable-length directory entries require careful bounds handling by consumers. Incorrect flag combinations can produce host results that are informational rather than standard errno failures, so wrappers and callers must inspect returned handles and result codes. Endianness, alignment, and UTF-8/UTF-16 assumptions are protocol risks.

## Test/build signals
Build-time `VMMDEV_ASSERT_SIZE()` checks detect layout drift for several shared structs. Runtime signals include successful mount, directory listing, file create/open/read/write, statfs, rename/remove, readlink, and symlink operations against a VirtualBox host. Compatibility testing should include old host versions because `vboxsf_map_folder()` handles `VERR_NOT_IMPLEMENTED`.
