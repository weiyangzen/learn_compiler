# Research: sources/linux/fs/smb/client/netlink.h

## Purpose
This header declares the CIFS generic netlink family and its lifecycle functions for use by the SMB client module.

## Important APIs and Data Structures
- `extern struct genl_family cifs_genl_family` exposes the family defined in `netlink.c`.
- `int cifs_genl_init(void)` registers the family.
- `void cifs_genl_exit(void)` unregisters the family.
- The include guard `_CIFS_NETLINK_H` prevents repeated declarations.

## Control Flow
The header has no executable control flow. It provides declarations so module initialization and teardown code can call netlink setup and cleanup, and so other CIFS code can reference the family if needed.

## Dependencies
The declarations require `struct genl_family` to be visible to translation units including this header, normally through netlink-related includes in the C file.

## Integration Points
`netlink.c` provides the definitions. CIFS module init/exit code calls the declared functions to wire SMB witness netlink support into the kernel generic netlink subsystem.

## Risks
- Keeping this header minimal reduces coupling, but any caller must include appropriate generic netlink definitions before using `cifs_genl_family` fields.
- Prototype drift between this header and `netlink.c` would break build-time linkage.

## Test and Build Signals
- Build signal is straightforward: translation units including this header should compile without duplicate declaration or missing type errors.
- Runtime behavior is covered by `netlink.c` registration and witness notification tests.
