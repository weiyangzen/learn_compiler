# Research: sources/linux/security/apparmor/Makefile

## Purpose

`security/apparmor/Makefile` defines the AppArmor object list, optional hashing object, KUnit test object, and generated headers for capability, rlimit, and network name tables used by AppArmor policy and securityfs introspection.

## Important APIs and Data Structures

- `obj-$(CONFIG_SECURITY_APPARMOR) += apparmor.o` builds the composite AppArmor object.
- `apparmor-y` lists core implementation objects including `apparmorfs.o`, `audit.o`, `capability.o`, `domain.o`, `file.o`, `lsm.o`, `net.o`, `policy*.o`, `label.o`, `mount.o`, `secid.o`, and `af_unix.o`.
- `apparmor-$(CONFIG_SECURITY_APPARMOR_HASH) += crypto.o` gates SHA-256 policy hashing support.
- Generated headers are `capability_names.h`, `rlim_names.h`, and `net_names.h`.
- Command macros `cmd_make-af`, `cmd_make-sock`, `cmd_make-caps`, and `cmd_make-rlim` derive lowercase string tables and securityfs masks from UAPI/kernel headers.

## Control Flow

Kbuild builds `apparmor.o` from `apparmor-y` plus optional objects. Before compiling users of generated names, dependency rules generate headers from `include/uapi/linux/capability.h`, `include/uapi/asm-generic/resource.h`, `include/linux/socket.h`, and `include/linux/net.h`. Clean rules remove generated headers.

## Dependencies

It depends on AppArmor Kconfig symbols, Kbuild composite-object behavior, `sed`, `tr`, shell command execution, and stable macro/enumerator formatting in capability, resource, socket, and network headers.

## Integration Points

Generated headers are included by AppArmor C files such as `capability.c`, `resource.o`, and `net.o`. The generated securityfs mask strings appear under AppArmor feature reporting so userspace policy tools can discover supported names.

## Risks

The generation rules parse headers with regular expressions; formatting changes or nonnumeric definitions can omit names or produce wrong tables. Object list changes must stay synchronized with Kconfig and exported prototypes. Generated rlimit mapping is architecture-sensitive because some architectures redefine resource numbers.

## Test and Build Signals

Signals include generated headers appearing in the object directory, successful AppArmor builds with and without `CONFIG_SECURITY_APPARMOR_HASH`, clean removing generated files, KUnit object building when requested, and securityfs feature masks matching the generated name tables.
