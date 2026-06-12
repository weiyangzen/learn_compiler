# Research: sources/linux/include/linux/uts.h

## Purpose
Defines default UTS strings for system name, node name, and domain name. These constants seed uname-visible identity before runtime hostname or domain changes.

## Important APIs/Data Structures
Exports `UTS_SYSNAME`, `UTS_NODENAME`, and `UTS_DOMAINNAME`. `UTS_NODENAME` is tied to `CONFIG_DEFAULT_HOSTNAME`; the other values are literal defaults.

## Control Flow
During UTS namespace initialization, kernel code copies these constants into namespace name storage. Later `sethostname` and `setdomainname` operations can replace node and domain names at runtime.

## Dependencies
Depends on Kconfig for `CONFIG_DEFAULT_HOSTNAME`. It has no includes and no runtime code.

## Integration Points
Used by UTS namespace and uname initialization code as the default identity source for the initial namespace and copied namespaces.

## Risks
Changing defaults affects visible system identity and tests expecting `Linux` or `(none)`. Very long configured hostnames must still satisfy utsname size limits in consuming code.

## Test/Build Signals
Build signals include configs with different `CONFIG_DEFAULT_HOSTNAME` values. Runtime validation is uname output at boot, hostname/domainname syscalls, and namespace copy behavior.
