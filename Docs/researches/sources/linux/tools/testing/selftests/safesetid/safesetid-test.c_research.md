# Research: sources/linux/tools/testing/selftests/safesetid/safesetid-test.c

## Purpose
Validates SafeSetID allowlist enforcement for UID, GID, supplementary groups, and user namespace UID mapping under restricted and unrestricted identities.

## Important APIs/Data Structures
Important constants define test identities `ROOT_UGID`, `RESTRICTED_PARENT_UGID`, allowed children, and `NO_POLICY_UGID`; `UGID_POLICY_STRING` is written to securityfs allowlist files. Helpers create passwd/group entries, mount securityfs, write policy, test setuid/setgid/setgroups in children, test user namespace mapping, and drop capabilities with libcap.

## Control Flow
Main ensures users/groups and securityfs, writes UID/GID policies, retains setid capabilities, switches first to an unrestricted identity and verifies user namespace mapping works, then switches to the restricted identity and verifies only allowed child IDs/groups succeed. It finally drops all caps and verifies setid attempts fail.

## Dependencies
Depends on SafeSetID securityfs files under `/sys/kernel/security/safesetid`, libcap, user namespace clone support, passwd/group database write access, mount support for securityfs, and standard fork/wait/setid APIs.

## Integration Points
The wrapper enforces root execution, while the makefile links libcap. Kernel integration is through the SafeSetID LSM policy interface and setid credential hooks.

## Risks
This test mutates `/etc/passwd` and `/etc/group` and explicitly does not clean them up. It also leaves written LSM policies in effect. It must run on disposable or controlled test systems with root privileges.

## Test/Build Signals
Success prints `test successful!` and exits zero. Failures call `die()` or return false from helper checks. Build requires `-lcap`; runtime requires CONFIG_SECURITYFS and CONFIG_SAFESETID.
