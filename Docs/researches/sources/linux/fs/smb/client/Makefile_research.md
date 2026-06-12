# Research: sources/linux/fs/smb/client/Makefile

## Purpose
This Makefile builds the Linux CIFS/SMB2/SMB3 VFS client module. It defines the core `cifs.o` object list, feature-gated object additions, generated error mapping tables, generated ASN.1 dependencies, and KUnit test objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_CIFS) += cifs.o` is the main client object.
- `cifs-y` lists core sources such as VFS glue, connection, directory/file/inode logic, SMB2 operations, ACLs, namespace/reparse handling, cached directories, Unicode conversion, SPNEGO ASN.1 glue, and generated negotiation token code.
- Feature additions use `cifs-$(CONFIG_...)` for xattrs, SPNEGO upcall, DFS, SWN, FS-Cache, SMB Direct, root filesystem, insecure legacy SMB1 code, and compression.
- Generated targets include SMB1 and SMB2 mapping table C files from Perl generator scripts.

## Control Flow
Kbuild composes `cifs.o` from `cifs-y` plus conditional `cifs-*` fragments. ASN.1 generated headers are explicit prerequisites for `asn1.o` and the ASN.1 object. Error mapping source files are generated from protocol status headers when their corresponding objects are built. KUnit test objects are built separately based on SMB test symbols.

## Dependencies
The file depends on Kbuild, the `CONFIG_CIFS*` symbols in `client/Kconfig`, generated ASN.1 files, `gen_smb1_mapping`, `gen_smb2_mapping`, `nterr.h`, `smberr.h`, and `../common/smb2status.h`.

## Integration Points
This Makefile links several researched files: `cached_dir.o`, `cifs_unicode.o`, `cifs_debug.o`, `asn1.o`, `cifs_spnego.o`, and `cifs_swn.o`. It also wires feature-specific source files outside this work item into one client module.

## Risks
Generated-source dependencies must be correct or incremental builds can race missing headers or stale mapping tables. Feature-gated objects must match Kconfig symbols; otherwise unresolved references or dead declarations can appear. Legacy SMB1 tables only build when insecure legacy support is enabled.

## Test/Build Signals
Build signals include clean incremental builds with generated ASN.1 files, SMB2 mapping generation, optional SMB1 mapping generation, feature toggles for each `cifs-*` fragment, and KUnit objects under `CONFIG_SMB_KUNIT_TESTS` and `CONFIG_SMB1_KUNIT_TESTS`.
