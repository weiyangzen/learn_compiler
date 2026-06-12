# Research: sources/linux/fs/smb/client/cifsroot.c

## Purpose

`cifsroot.c` implements early boot SMB root filesystem parameter handling. It parses the `cifsroot=` kernel command-line option, extracts a UNC path and IPv4 server address, combines default and user mount options, sets `ROOT_DEV` to CIFS, and exposes the parsed device/options to root-mount code through `cifs_root_data()`.

## Important APIs/Data Structures

- `DEFAULT_MNT_OPTS` defaults to `vers=1.0,cifsacl,mfsymlinks,rsize=1048576,wsize=65536,uid=0,gid=0,hard,rootfs`.
- Static initdata buffers: `root_dev[2048]` for the UNC path and `root_opts[1024]` for mount options.
- `parse_srvaddr()` extracts digits and dots from the server component and converts the IPv4 string with `in_aton()`.
- `cifs_root_setup()` is registered through `__setup("cifsroot=", ...)`.
- `cifs_root_data(char **dev, char **opts)` returns parsed boot data or an error.

## Control Flow

- During boot parameter parsing, `cifs_root_setup()` sets `ROOT_DEV = Root_CIFS`.
- If the argument starts with `//`, it finds the share separator, terminates the UNC portion at the first comma or end of string, checks buffer lengths, copies the UNC path, parses the server IPv4 address, and appends any user options after `DEFAULT_MNT_OPTS`.
- The parsed server address is stored in the global `root_server_addr`.
- Later, `cifs_root_data()` checks that a UNC path was stored and `root_server_addr` is not `INADDR_NONE`; on success it returns pointers to `root_dev` and `root_opts`.

## Dependencies

- Uses early init, root device, string, ctype, kernel logging, IPv4, and IP autoconfiguration headers.
- Depends on rootfs infrastructure symbols such as `ROOT_DEV`, `Root_CIFS`, and `root_server_addr`.
- This file is written for early boot SMB root filesystem support and uses `__initdata`/`__setup` entry points.

## Integration Points

- The `__setup` hook connects kernel command-line parsing to CIFS root setup.
- Integration depends on early boot code calling the `__setup("cifsroot=", ...)` parser and later using `cifs_root_data()`.

## Risks

- IPv6 is explicitly unsupported; `parse_srvaddr()` has a TODO and accepts only digits/dots.
- Defaulting to `vers=1.0` requires legacy SMB/CIFS support and is security-sensitive compared with modern SMB dialects.
- Fixed-size buffers reject or truncate long UNC/options strings; overflow is guarded but configuration can fail during boot.
- Server-address parsing ignores non-address hostname text and may produce `INADDR_NONE` for unsupported formats.

## Test/Build Signals

- Build coverage should ensure this early-init source resolves rootfs symbols such as `ROOT_DEV`, `Root_CIFS`, and `root_server_addr`.
- Validation requires boot-command-line tests such as `cifsroot=//192.0.2.10/share,opts`, checking `ROOT_DEV`, `root_server_addr`, generated mount options, and failure messages for missing/invalid server address or overlong input.
