# Research: sources/linux/fs/autofs/Kconfig

## Purpose
This Kconfig entry exposes kernel automounter support as `CONFIG_AUTOFS_FS`. It lets builders include the autofs filesystem built-in, as a module, or omit it.

## Important APIs/Data Structures
- `config AUTOFS_FS` defines a tristate option titled `Kernel automounter support (supports v3, v4 and v5)`.
- The help text documents the relationship between kernel autofs support and userspace automount tools.

## Control Flow
There is no runtime control flow. During kernel configuration, enabling this option controls whether the autofs object list in the local Makefile is compiled and linked.

## Dependencies
The entry does not declare explicit Kconfig dependencies in this file. It assumes the surrounding kernel filesystem infrastructure and recommends userspace tools from the kernel autofs daemon distribution; it also mentions NFS support as commonly useful.

## Integration Points
`sources/linux/fs/autofs/Makefile` consumes `CONFIG_AUTOFS_FS` through `obj-$(CONFIG_AUTOFS_FS) += autofs4.o`. When selected as `m`, the module name is `autofs`. The configured code provides kernel support for automount daemon protocols v3, v4, and v5.

## Risks
The help text is the main user-facing guidance; inaccurate guidance could lead to kernels without needed automount support or with unnecessary filesystem code. Since no dependencies are declared here, integration problems would come from missing broader filesystem/module infrastructure rather than this entry.

## Test/Build Signals
Configuration tests should verify `n`, `m`, and `y` selections. Build signals are absence of autofs objects for `n`, `autofs.ko` generation for `m`, and built-in linkage for `y`.
