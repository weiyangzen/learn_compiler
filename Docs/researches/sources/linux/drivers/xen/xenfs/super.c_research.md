# Research: sources/linux/drivers/xen/xenfs/super.c

## Purpose
Registers the `xenfs` pseudo filesystem and defines the fixed files exposed to Xen guests or the initial domain.

## Important APIs/data structures
Important objects are `capabilities_file_ops`, `xenfs_fill_super`, `xenfs_context_ops`, and `xenfs_type`. The file exposes `xenbus`, `capabilities`, and `privcmd` in normal Xen domains, and adds `xsd_kva`, `xsd_port`, plus optional `xensyms`, for the initial domain.

## Control flow
At module init, registration occurs only if `xen_domain()` is true. Mount setup uses `get_tree_single`, then `simple_fill_super` with one of two `tree_descr` arrays depending on `xen_initial_domain()`. Reads from `capabilities` return `control_d` only in the initial domain. Module exit unregisters only in Xen domains.

## Dependencies
Depends on VFS fs_context helpers, `simple_fill_super`, Xen domain predicates, `xen_xenbus_fops`, `xen_privcmd_fops`, and local declarations for xenstored/xensyms file operations.

## Integration points
Provides the mountable filesystem used by userspace tools to access Xen bus and privileged Xen command interfaces. Its entries are backed by xenbus, privcmd, xenstored, and xensyms code from nearby Xen drivers.

## Risks
The node table is static, so file permissions and initial-domain gating must be correct. Exposing `xsd_kva` or `xsd_port` outside the initial domain would be a security issue. Missing conditional objects would break references to optional file operations.

## Test/build signals
Build signals include `CONFIG_XENFS`, `CONFIG_XEN_DOM0`, and `CONFIG_XEN_SYMS`. Runtime signals are successful `mount -t xenfs xenfs ...`, expected file presence by domain type, and `capabilities` returning `control_d` only for dom0.
