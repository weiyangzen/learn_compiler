# Research: sources/linux/include/linux/uts_namespace.h

## Purpose
Defines the UTS namespace object and lifecycle helpers for isolating hostname and domain name state. It connects UTS namespace data with namespace common infrastructure and user namespace ownership.

## Important APIs/Data Structures
Important type is `uts_namespace`, containing `kref`, `new_utsname`, `user_namespace`, and `ns_common`. APIs include `to_uts_ns`, `get_uts_ns`, `copy_utsname`, `free_uts_ns`, `put_uts_ns`, and `uts_ns_init`, with disabled namespace stubs when UTS namespaces are not configured.

## Control Flow
Namespace initialization creates `init_uts_ns`. Clone or unshare calls `copy_utsname` to share or copy the UTS namespace according to flags. References are acquired with `get_uts_ns` and released with `put_uts_ns`, freeing through kref when the last reference drops.

## Dependencies
Includes `linux/ns_common.h` and `uapi/linux/utsname.h`, and references `init_user_ns`. It depends on kref behavior through the structure and namespace configuration.

## Integration Points
Used by clone/unshare, nsproxy handling, uname, sethostname, setdomainname, proc namespace display, and user namespace ownership checks.

## Risks
Reference counts must be balanced across task namespace sharing and teardown. UTS namespace disabled stubs return initial namespace behavior and reject copying, so call sites must respect configuration. User namespace ownership affects permission checks.

## Test/Build Signals
Build signals include UTS namespace enabled and disabled configurations. Runtime tests should cover clone/unshare with UTS namespace flags, hostname isolation, reference release, and proc namespace ownership.
