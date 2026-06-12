# Research: sources/linux/fs/nfsd/idmap.h

## Purpose
`idmap.h` declares NFSD identity-mapping initialization and NFSv4 owner/group encode/decode helpers.

## Important APIs/Data Structures
- `nfsd_idmap_init()` and `nfsd_idmap_shutdown()` manage per-net idmapping caches when `CONFIG_NFSD_V4` is enabled.
- Without NFSv4 support, inline stubs make idmap init/shutdown no-ops.
- `nfsd_map_name_to_uid()` and `nfsd_map_name_to_gid()` convert NFS names to kernel uid/gid values.
- `nfsd4_encode_user()` and `nfsd4_encode_group()` encode kernel uid/gid values into NFSv4 XDR owner/group fields.

## Control Flow
The header has no implementation control flow beyond compile-time selection of real idmap lifecycle functions versus no-op stubs.

## Dependencies
- SunRPC service request types and XDR stream types.
- Linux NFS idmap infrastructure.
- Network namespace initialization for NFSv4 idmapping.

## Integration Points
- NFSv4 attribute encoding/decoding and ACL handling use these mappings for owner and group strings.
- NFSD per-network-namespace startup and shutdown call the idmap lifecycle hooks.

## Risks
- Mapping correctness depends on namespace, domain, and NFSv4 idmapping configuration outside this header.
- The no-op stubs are only safe when NFSv4 is disabled; NFSv4 code must not assume idmap caches exist in that configuration.
- Encoding helpers return NFS status codes, so callers must not treat them as plain errno values.

## Test/Build Signals
- Build both `CONFIG_NFSD_V4=y` and disabled configurations.
- Runtime signals include correct NFSv4 owner/group attribute round-trips and name-to-id behavior under different idmapping domains.
