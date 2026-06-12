# Research: sources/linux/fs/smb/Kconfig

## Purpose
This Kconfig file is the top-level configuration entry point for the SMB filesystem subtree. It sources client, server, and SMB Direct configuration menus, defines a hidden aggregate `SMBFS` symbol, and exposes common SMB KUnit test selection.

## Important APIs/Data Structures
- `source "fs/smb/client/Kconfig"` brings in CIFS/SMB client options.
- `source "fs/smb/server/Kconfig"` brings in ksmbd server options.
- `source "fs/smb/smbdirect/Kconfig"` brings in SMB Direct transport support.
- `config SMBFS` is a tristate aggregate defaulting to built-in or module when either client or server is enabled.
- `config SMB_KUNIT_TESTS` enables common SMB KUnit tests when `SMBFS && KUNIT`.

## Control Flow
Kconfig processing evaluates the sourced submenus first, then derives `SMBFS` from `CIFS` or `SMB_SERVER`. The test option depends on the aggregate and KUnit availability, with `KUNIT_ALL_TESTS` as its default driver.

## Dependencies
The file depends on symbols defined in the client, server, and smbdirect Kconfig files, plus global `KUNIT` and `KUNIT_ALL_TESTS` symbols.

## Integration Points
`SMBFS` drives the top-level SMB Makefile's inclusion of shared SMB code. `SMB_KUNIT_TESTS` is consumed by client and common test Makefile rules, including SMB1 and SMB2 mapping tests in the client Makefile.

## Risks
Because `SMBFS` is hidden and derived, mismatched defaults could omit shared code needed by enabled client/server features. Test selection depends on both common and protocol-specific options, so disabling legacy SMB1 support also disables SMB1-specific tests.

## Test/Build Signals
Build signals are `.config` combinations where `CIFS`, `SMB_SERVER`, or both are built-in or modules. KUnit signals include `SMB_KUNIT_TESTS=y/m` with `KUNIT_ALL_TESTS` and protocol-specific test objects selected downstream.
