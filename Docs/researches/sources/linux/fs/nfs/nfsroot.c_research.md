# Research: sources/linux/fs/nfs/nfsroot.c

## Purpose

`nfsroot.c` prepares the early-boot data needed to mount the kernel root filesystem over NFS. It combines kernel command-line `nfsroot=` parameters, IP autoconfiguration results, DHCP/BOOTP root-path data, default NFS mount options, and mandatory NFS-root options into the device string and text mount option string passed to the normal NFS mount path.

## Important APIs and Data Structures

- `NFS_ROOT` is the default export path template, `"/tftpboot/%s"`, where `%s` is replaced later with `utsname()->nodename`.
- `NFS_DEF_OPTIONS` selects default mount options based on configured protocol support: NFSv2, NFSv3, or otherwise NFSv4, always with TCP and 4096-byte read/write sizes.
- `nfs_root_parms` stores the parsed `nfsroot=` command-line payload.
- `nfs_root_options` stores the text mount options that will be handed to the NFS superblock mount parser.
- `servaddr` holds the NFS server IPv4 address in network byte order.
- `nfs_export_path` stores the final export path after command-line/DHCP parsing and `%s` substitution.
- `nfs_root_device` stores the final `server:/path` device string.
- `nfs_root_setup()` is registered with `__setup("nfsroot=", ...)` and captures command-line root data early.
- `nfs_root_data(char **root_device, char **root_data)` is the externally visible initializer that returns prepared strings to the root-mount code.

## Control Flow

Boot-time parsing starts in `nfs_root_setup()`. It marks `ROOT_DEV` as `Root_NFS`, stores the user-provided line directly when it starts like an IP/path/options form, or treats other text as a hostname-style token to be inserted into the default `/tftpboot/%s` path. It then calls `root_nfs_parse_addr()` on `nfs_root_parms`; that helper removes any leading server address from the string and updates `root_server_addr`.

When the kernel later needs mount data, `nfs_root_data()` copies `root_server_addr` into `servaddr` and rejects missing server addresses. It then calls the internal `root_nfs_data()`.

`root_nfs_data()` allocates a temporary export-path buffer initialized to `NFS_ROOT`. It first applies `root_server_path` from IP autoconfiguration when present, then applies command-line `nfs_root_parms` so explicit boot parameters override DHCP option 17. Each source is parsed by `root_nfs_parse_options()`, which splits the export path from comma-separated NFS options.

After optional inputs are processed, `root_nfs_data()` appends mandatory options `nolock,addr=<server-ip>` so they override earlier options. It substitutes `utsname()->nodename` into the path template and formats the final device string as `<server-ip>:<export-path>`. On success, `nfs_root_data()` returns pointers to `nfs_root_device` and `nfs_root_options`.

## Dependencies

- Early boot setup uses `__setup`, `__init`, and `__initdata`.
- Root-device state comes from `<linux/root_dev.h>` via `ROOT_DEV` and `Root_NFS`.
- IP autoconfiguration state comes from `<net/ipconfig.h>`, including `root_server_addr`, `root_server_path`, and `root_nfs_parse_addr()`.
- NFS limits and filesystem declarations come from `<linux/nfs.h>` and `<linux/nfs_fs.h>`.
- Kernel string and allocation helpers include `strscpy()`, `strlcat()`, `strsep()`, `snprintf()`, `kzalloc()`, and `kfree()`.
- Debug output uses `NFSDBG_ROOT`, `NFSDBG_MOUNT`, `nfs_debug`, `dprintk()`, and `printk()`.

## Integration Points

- The command line interface is `nfsroot=[<server-ip>:]<root-dir>[,<nfs-options>]`; the file also supports `nfsrootdebug` when `NFS_DEBUG` is enabled.
- The output of this file is consumed by the kernel root mount path through `nfs_root_data()`, which provides a text device string and options string suitable for the regular NFS client mount implementation.
- IP autoconfiguration and DHCP option 17 can provide the server path, while the command line can override or extend it.
- `utsname()->nodename` is expected to have been set by IP autoconfiguration before final path formatting, making `%s` substitutions resolve to the client hostname or IP-derived node name.

## Risks

- The code operates with fixed-size early-boot buffers. Overlong paths or option strings are rejected, but changes to defaults or mandatory options must preserve those bounds.
- `root_nfs_data()` uses the export-path string as the format string for `snprintf(nfs_export_path, ..., tmp, utsname()->nodename)`. This is intentional for `%s` substitution, but unexpected `%` sequences in boot-supplied paths would be interpreted as formatting directives.
- Option ordering matters. DHCP options are processed first, command-line options second, and mandatory `nolock,addr=` options last so later text overrides earlier text in the downstream mount parser.
- Only IPv4 address formatting is represented here through `%pI4` and `INET_ADDRSTRLEN`; this file does not prepare IPv6 NFS-root device strings.
- Error handling is early-boot oriented: failures are logged and reported as `-1`, leaving recovery to root-mount fallback or panic paths elsewhere.

## Test and Build Signals

- Build coverage requires a kernel configuration that includes NFS root support and compatible NFS client protocol options, ensuring the selected `NFS_DEF_OPTIONS` branch compiles.
- Boot tests should cover no server address, DHCP option 17 only, command-line `nfsroot=` only, combined DHCP plus command-line overrides, default path substitution, and overlong path/options rejection.
- Useful runtime logs include `Root-NFS: DHCPv4 option 17: ...`, `Root-NFS: nfsroot=...`, and the explicit error messages for missing server address, allocation failure, overlong mount options, or overlong root device name.
- `nfsrootdebug` builds under `NFS_DEBUG` should enable root and mount debug classes through `nfs_debug`.
