# Research: sources/linux/fs/smb/Makefile

## Purpose
This Makefile connects top-level SMB configuration symbols to subtree builds. It includes common SMB helpers, SMB Direct support, the CIFS/SMB client, and the SMB server according to Kconfig selections.

## Important APIs/Data Structures
- `obj-$(CONFIG_SMBFS) += common/` builds common SMB code when client or server support is enabled.
- `obj-$(CONFIG_SMBDIRECT) += smbdirect/` builds SMB Direct transport helpers.
- `obj-$(CONFIG_CIFS) += client/` builds the CIFS/SMB client subtree.
- `obj-$(CONFIG_SMB_SERVER) += server/` builds the kernel SMB server subtree.

## Control Flow
Kbuild expands each `obj-*` line according to configuration. Built-in symbols compile into vmlinux; module symbols compile into module objects for their subdirectories.

## Dependencies
The file depends on `CONFIG_SMBFS`, `CONFIG_SMBDIRECT`, `CONFIG_CIFS`, and `CONFIG_SMB_SERVER`, which are set by the Kconfig files sourced from `fs/smb/Kconfig`.

## Integration Points
It is the parent build dispatcher for `fs/smb/client/Makefile`, server build rules, common protocol helpers, and smbdirect transport code. The client Makefile in this work item is reached through `obj-$(CONFIG_CIFS)`.

## Risks
The aggregate `SMBFS` must remain aligned with client/server selections or common helpers may not be built. Feature dependencies are delegated to Kconfig, so this file assumes configuration symbols are already valid.

## Test/Build Signals
Build verification is configuration-matrix oriented: client-only, server-only, both enabled, SMB Direct enabled, built-in versus module builds, and all-disabled cases should produce the expected subdirectory traversal.
