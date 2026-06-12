# Research: sources/linux/fs/udf/Kconfig

## Purpose
`Kconfig` exposes the UDF filesystem build option. It defines `CONFIG_UDF_FS` as a tristate feature for mounting UDF media such as CD-ROMs, DVDs, packet-written CD-RWs, and removable disks.

## Important APIs/Data Structures
- `config UDF_FS`: enables UDF as built-in, module, or disabled.
- Selected dependencies: `BUFFER_HEAD`, `CRC_ITU_T`, `NLS`, and `LEGACY_DIRECT_IO`.
- Help text documents that the module name is `udf` and points users to `Documentation/filesystems/udf.rst`.

## Control Flow
There is no runtime control flow. During kernel configuration, selecting `UDF_FS` causes Kbuild to compile the UDF object list from the matching Makefile and makes buffer-head, CRC, NLS, and legacy direct-I/O support available.

## Dependencies
The option depends implicitly on filesystem and block-layer infrastructure available in the kernel tree and explicitly selects the helper features used by the UDF implementation files in this subset.

## Integration Points
- `sources/linux/fs/udf/Makefile` consumes `CONFIG_UDF_FS` through `obj-$(CONFIG_UDF_FS) += udf.o`.
- `balloc.c`, `directory.c`, `dir.c`, `file.c`, `ialloc.c`, `inode.c`, and `lowlevel.c` rely on the selected buffer-head and CRC support.
- NLS selection supports filename conversion paths referenced by directory iteration.

## Risks
- Missing selected dependencies would appear as compile/link failures in UDF source files.
- Changing tristate behavior or selected symbols affects whether UDF can be built as a module and whether helper APIs are guaranteed.
- Help text affects user configuration expectations but not runtime behavior.

## Test/Build Signals
- Build signals are `CONFIG_UDF_FS=y`, `CONFIG_UDF_FS=m`, and `CONFIG_UDF_FS=n`.
- A module build should produce `udf.ko`; a built-in configuration should link UDF into the kernel image.
