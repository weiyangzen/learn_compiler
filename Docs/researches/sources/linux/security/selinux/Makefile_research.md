# Research: sources/linux/security/selinux/Makefile

## Purpose

This Makefile describes how the SELinux kernel object is built inside the Linux kernel tree. It selects the main object list, config-dependent optional objects, include paths, generated header rules, and the host-side `genheaders` program used to generate SELinux class and permission headers.

## Important APIs/data structures

This file is build metadata rather than C code. Its important build variables are:

- `obj-$(CONFIG_SECURITY_SELINUX) := selinux.o`, which adds SELinux to the kernel build when configured.
- `ccflags-y`, adding `security/selinux` and `security/selinux/include` to the compiler include path.
- `ccflags-$(CONFIG_SECURITY_SELINUX_DEBUG) += -DDEBUG`, enabling SELinux debug compilation.
- `selinux-y`, the object list linked into `selinux.o`.
- Optional object additions for `CONFIG_SECURITY_NETWORK_XFRM`, `CONFIG_NETLABEL`, `CONFIG_SECURITY_INFINIBAND`, and `CONFIG_IMA`.
- `genhdrs := flask.h av_permissions.h`, the generated header targets.
- `hostprogs := genheaders`, declaring the host build tool.
- `HOST_EXTRACFLAGS`, adding the SELinux include path for the host generator.

## Control flow

The build flow starts by deciding whether `selinux.o` is needed from `CONFIG_SECURITY_SELINUX`. If yes, kbuild compiles the objects listed in `selinux-y`, plus optional objects selected by related kernel configuration symbols.

Before SELinux objects compile, the Makefile makes each object depend on `$(obj)/flask.h`. The `flask.h` target depends on the host tool `$(obj)/genheaders` and uses `if_changed` to run `genheaders`, which emits both `flask.h` and `av_permissions.h`.

Comments note that future kbuild cleanup could use grouped targets once the minimum make version supports them. The current rule uses `flask.h` as the dependency anchor even though the command generates two headers.

## Dependencies

The object list depends on SELinux source files such as `avc.o`, `hooks.o`, `selinuxfs.o`, network labeling files, and security-server files under `ss/`. It also depends on generated headers from `genheaders.c`.

The host generator depends on include files under `security/selinux/include`, specifically the class and initial SID mappings included by `genheaders.c`. Optional objects depend on external kernel configuration for XFRM, NetLabel, InfiniBand security, and IMA.

## Integration points

This Makefile integrates SELinux with the top-level kernel build through kbuild variables. It coordinates generated header production for C sources that need `flask.h` and `av_permissions.h`, and it connects Kconfig symbols to object inclusion.

The generated headers bridge policy metadata in include files to compiled SELinux enforcement code. `avc.c` is one of the core objects listed in `selinux-y`, so changes to the AVC implementation are compiled into `selinux.o` when SELinux is enabled.

## Risks

The generated-header dependency is deliberately conservative but slightly indirect: objects depend on `flask.h`, while the command also writes `av_permissions.h`. If the generator behavior or target set changes without updating the Makefile, stale or missing generated headers could break builds.

Optional object inclusion must stay synchronized with code references and Kconfig symbols. Adding code paths for XFRM, NetLabel, InfiniBand, or IMA without matching Makefile entries can create unresolved symbols or disabled functionality.

Because `genheaders` is a host program, include paths and host compiler flags must be valid for the build host, not only the target kernel compiler.

## Test/build signals

The primary signal is a successful kernel build with `CONFIG_SECURITY_SELINUX=y`. Rebuilds after touching class mapping headers should regenerate `flask.h` and `av_permissions.h`.

Additional build matrix signals include enabling `CONFIG_SECURITY_SELINUX_DEBUG`, `CONFIG_SECURITY_NETWORK_XFRM`, `CONFIG_NETLABEL`, `CONFIG_SECURITY_INFINIBAND`, and `CONFIG_IMA` to confirm optional object linkage. A clean build should show the `GEN` rule for `flask.h av_permissions.h` when generated headers are absent or stale.
