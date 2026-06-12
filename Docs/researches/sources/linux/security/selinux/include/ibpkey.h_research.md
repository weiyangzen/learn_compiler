# Research: sources/linux/security/selinux/include/ibpkey.h

## Purpose
`ibpkey.h` declares the SELinux Infiniband PKey SID cache interface and provides safe no-op fallbacks when Infiniband security support is disabled.

## Important APIs/Data Structures
The public APIs are `sel_ib_pkey_flush()` and `sel_ib_pkey_sid(u64 subnet_prefix, u16 pkey, u32 *sid)`. With `CONFIG_SECURITY_INFINIBAND`, they are implemented in `ibpkey.c`; otherwise inline fallbacks return no error and set the SID to `SECINITSID_UNLABELED`.

## Control Flow
Callers request a SID for a subnet/PKey pair through `sel_ib_pkey_sid()`. If Infiniband SELinux support is compiled out, the fallback avoids conditional code in callers by returning an unlabeled SID. Flush calls become empty.

## Dependencies
The header depends on `<linux/types.h>` and local `flask.h` for `SECINITSID_UNLABELED`.

## Integration Points
`hooks.c` includes this header for Infiniband access checks and AVC reset flushing. `initcalls.h` declares the init function implemented by `ibpkey.c`.

## Risks
The fallback unlabeled SID must be acceptable for callers that still compile without Infiniband security; otherwise checks could behave differently across configs. Callers should not assume caching exists unless `CONFIG_SECURITY_INFINIBAND` is enabled.

## Test/Build Signals
Build signals are clean compilation with and without `CONFIG_SECURITY_INFINIBAND`. Runtime signals include correct PKey access decisions with the feature enabled and harmless no-op behavior with it disabled.
