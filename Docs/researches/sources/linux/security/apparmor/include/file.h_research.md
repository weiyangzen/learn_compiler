# Research: sources/linux/security/apparmor/include/file.h

## Purpose
This header declares AppArmor file and path mediation APIs, file-security context layout, execution-transition index encoding, and helpers that map Linux file flags to AppArmor permission masks.

## Important APIs/data structures
`struct aa_file_ctx` is stored in the file LSM blob and contains a spinlock, cached label, and allowed permissions from open time. `struct path_cond` carries owner uid and mode conditions for path rules. Execution-transition bits such as `AA_X_NAME`, `AA_X_TABLE`, `AA_X_UNSAFE`, `AA_X_CHILD`, `AA_X_INHERIT`, and `AA_X_UNCONFINED` encode how an exec rule maps to a destination. `aa_map_file_to_perms()` maps `FMODE_READ`, `FMODE_WRITE`, `O_APPEND`, `O_TRUNC`, and `O_CREAT` into AppArmor permissions.

## Control flow
Path operations call `aa_path_perm()` or lower-level `__aa_path_perm()` after resolving a pathname and conditional data. File operations call `aa_file_perm()` against an already-open file and its cached context. Link operations use `aa_path_link()`, while exec/file inheritance uses `aa_inherit_files()`.

## Dependencies
It depends on Linux file flags and spinlocks plus AppArmor domain, DFA matching, and permission definitions. It also uses the file blob offset from `apparmor_blob_sizes`.

## Integration points
`lsm.c` allocates, frees, and uses `aa_file_ctx` in file hooks. `policy.h` embeds file policydbs in rulesets. `domain.h` and exec hooks rely on the xindex constants for domain transitions.

## Risks
Open-time cached permissions must not be mistaken for all future permissions; later checks may require revalidation. Incorrect flag-to-permission mapping can overgrant append/truncate/create behavior. The xindex bit layout is shared with policy generation and unpacking, so incompatible changes would break loaded policy interpretation.

## Test/build signals
Runtime signals include expected denials/audits for open, read/write, append, truncate, link, mmap, mprotect, and inherited file descriptors across exec transitions. Build signals include successful compilation of file LSM hooks and domain transition code.
